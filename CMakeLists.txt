cmake_minimum_required(VERSION 3.22.1)

project("driver-assist-llm")

# Define the library name
add_library(
        driver-assist-llm
        SHARED
        native-lib.cpp)

find_library(
        log-lib
        log)

# Integration for llama.cpp
# The user is expected to clone llama.cpp into app/src/main/cpp/llama.cpp
# git clone https://github.com/ggerganov/llama.cpp

# Allow user to specify LLAMA_PATH via -DLLAMA_PATH=...
if(NOT DEFINED LLAMA_PATH)
    set(LLAMA_PATH "${CMAKE_CURRENT_SOURCE_DIR}/llama.cpp")
endif()

find_package(Git)

# Auto-initialize submodules if they are missing (e.g. fresh clone)
if(GIT_FOUND AND (NOT EXISTS "${LLAMA_PATH}/CMakeLists.txt" OR NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/Vulkan-Headers/include/vulkan/vulkan.hpp"))
    message(STATUS "Submodules missing. Attempting to initialize...")
    execute_process(
        COMMAND ${GIT_EXECUTABLE} submodule update --init --recursive
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/../../../.."
        RESULT_VARIABLE SUBMODULE_INIT_RES
    )
    if(NOT SUBMODULE_INIT_RES EQUAL 0)
        message(WARNING "Failed to auto-initialize submodules. Please run 'git submodule update --init --recursive' manually.")
    endif()
endif()

message(STATUS "Searching for llama.cpp at: ${LLAMA_PATH}")

if(EXISTS "${LLAMA_PATH}/CMakeLists.txt")
    # Apply Android patches if requested
    if(APPLY_PATCHES AND GIT_FOUND AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/patches/android_vulkan.patch")
        message(STATUS "Checking if Android Vulkan patch needs to be applied...")
        execute_process(
            COMMAND ${GIT_EXECUTABLE} apply --check "${CMAKE_CURRENT_SOURCE_DIR}/patches/android_vulkan.patch"
            WORKING_DIRECTORY "${LLAMA_PATH}"
            RESULT_VARIABLE PATCH_CHECK_RES
            OUTPUT_QUIET
            ERROR_QUIET
        )
        
        if(PATCH_CHECK_RES EQUAL 0)
            message(STATUS "Applying android_vulkan.patch to llama.cpp...")
            execute_process(
                COMMAND ${GIT_EXECUTABLE} apply "${CMAKE_CURRENT_SOURCE_DIR}/patches/android_vulkan.patch"
                WORKING_DIRECTORY "${LLAMA_PATH}"
                RESULT_VARIABLE PATCH_APPLY_RES
            )
            if(NOT PATCH_APPLY_RES EQUAL 0)
                message(FATAL_ERROR "Failed to apply android_vulkan.patch!")
            endif()
        else()
            message(STATUS "Patch appears to be already applied or incompatible. Skipping.")
        endif()
    endif()

    # Configure llama.cpp build options for Android
    set(LLAMA_BUILD_COMMON ON)
    set(LLAMA_BUILD_TESTS OFF)
    set(LLAMA_BUILD_EXAMPLES OFF)
    set(LLAMA_BUILD_SERVER OFF)

    set(GGML_VULKAN ON CACHE BOOL "" FORCE)
    set(GGML_OPENMP OFF CACHE BOOL "" FORCE)
    set(GGML_LLAMAFILE OFF CACHE BOOL "" FORCE)
    set(GGML_VULKAN_INTEGER_DOT_GLSLC_SUPPORT OFF CACHE BOOL "" FORCE)

    find_program(HOST_GLSLC NAMES glslc)
    if (HOST_GLSLC)
        set(Vulkan_GLSLC_EXECUTABLE "${HOST_GLSLC}" CACHE FILEPATH "" FORCE)
    endif()
    
    # Add llama.cpp as a subdirectory
    add_subdirectory("${LLAMA_PATH}" llama_build)

    set(VULKAN_HEADERS_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/Vulkan-Headers/include")
    if (TARGET ggml-vulkan AND EXISTS "${VULKAN_HEADERS_INCLUDE_DIR}/vulkan/vulkan.hpp")
        target_include_directories(ggml-vulkan PRIVATE "${VULKAN_HEADERS_INCLUDE_DIR}")
    endif()
    
    # Link against llama and common libraries
    # Note: Target names might vary based on llama.cpp version (llama vs llama-static, etc.)
    # Modern llama.cpp exposes 'llama' target
    target_link_libraries(
            driver-assist-llm
            llama
            common
            ${log-lib})
            
    target_include_directories(driver-assist-llm PRIVATE 
        "${LLAMA_PATH}/include"
        "${LLAMA_PATH}/common"
        "${LLAMA_PATH}"
    )
    
    add_definitions(-DENABLE_LLAMA_CPP)
else()
    message(WARNING "llama.cpp not found at ${LLAMA_PATH}. Native inference will not work.")
    target_link_libraries(
            driver-assist-llm
            ${log-lib})
endif()
