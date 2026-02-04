# Llama.cpp Android Build Guide (Vulkan Support)

이 가이드는 `llama.cpp`를 안드로이드 프로젝트에 통합하고, Vulkan GPU 가속을 지원하며, 안드로이드 호환성 패치를 자동으로 적용하는 빌드 환경을 구축하는 방법을 설명합니다.

## 📂 필수 파일 구성

이 폴더(`llama_build_guide`)에 포함된 파일들을 안드로이드 프로젝트의 `app/src/main/cpp` 경로에 복사하여 사용합니다.

| 파일 | 설명 | 대상 경로 |
|---|---|---|
| `CMakeLists.txt` | 빌드 스크립트. 서브모듈 자동 체크, 패치 적용, CMake 옵션 설정 포함. | `app/src/main/cpp/CMakeLists.txt` |
| `patches/android_vulkan.patch` | 안드로이드 Vulkan 호환성 문제를 해결하는 필수 패치 파일. | `app/src/main/cpp/patches/android_vulkan.patch` |
| `build.gradle.kts.snippet` | `app/build.gradle.kts`에 추가해야 할 설정 코드 조각. | (참고용) |

## 🚀 설치 및 설정 방법

### 1. 파일 복사
위의 "필수 파일 구성" 표를 참고하여 `CMakeLists.txt`와 `patches` 폴더를 `app/src/main/cpp/` 아래로 복사합니다.

### 2. 서브모듈 설정
`app/src/main/cpp` 폴더 안에서 다음 명령어로 `llama.cpp`와 `Vulkan-Headers`를 서브모듈로 추가합니다.

```bash
cd app/src/main/cpp
git submodule add https://github.com/ggml-org/llama.cpp llama.cpp
git submodule add https://github.com/KhronosGroup/Vulkan-Headers Vulkan-Headers
```

### 3. Gradle 설정 (`app/build.gradle.kts`)
`build.gradle.kts.snippet` 파일의 내용을 참고하여 `app/build.gradle.kts`를 수정합니다. 핵심은 `externalNativeBuild` 블록에 `-DAPPLY_PATCHES=ON` 옵션을 전달하는 것입니다.

```kotlin
android {
    defaultConfig {
        externalNativeBuild {
            cmake {
                cppFlags("-std=c++17")
                arguments("-DAPPLY_PATCHES=ON", "-DANDROID_STL=c++_shared")
            }
        }
    }
    externalNativeBuild {
        cmake {
            path("src/main/cpp/CMakeLists.txt")
        }
    }
}
```

### 4. 빌드 및 실행
Android Studio에서 `Sync Project with Gradle Files`를 실행하고 앱을 빌드합니다.
빌드 시 `CMakeLists.txt`가 자동으로 다음 작업을 수행합니다:
1.  서브모듈이 비어있으면 `git submodule update --init` 수행
2.  `patches/android_vulkan.patch`가 존재하면 `llama.cpp`에 패치 적용
3.  `GGML_VULKAN=ON` 등 최적화 옵션으로 네이티브 라이브러리 빌드

## ⚠️ 주의사항
*   **패치 적용**: `android_vulkan.patch`는 `llama.cpp`의 특정 버전(또는 최신 버전)에서 발생하는 안드로이드 Vulkan 컴파일 오류를 해결합니다. `llama.cpp`가 업데이트되어 패치 내용이 충돌하거나 필요 없어질 경우, `CMakeLists.txt`가 경고를 띄우거나 패치를 스킵할 수 있습니다.
*   **NDK 버전**: 이 설정은 NDK 26.x 이상을 권장합니다.

---
**작성일**: 2026-02-04
**작성자**: Cascade Assistant
