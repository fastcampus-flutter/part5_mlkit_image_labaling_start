## 2026-12-06
1. **Flutter / Dart SDK 최신화**
   - Flutter `3.50.1` / Dart `3.14.0` 환경 기준으로 마이그레이션
   - `pubspec.yaml`의 Dart SDK 제약 조건을 `>=3.0.0 <4.0.0` -> `^3.14.0`으로 업데이트
   - 더 이상 필요하지 않은 `dependency_overrides` (`win32: 5.13.0`) 제거

2. **주요 패키지 업데이트 내역**
   - `cupertino_icons`: `^1.0.8` -> `^2.0.0`
   - `image_picker`: `^1.1.2` -> `^1.2.4`
   - `camera`: `^0.11.1` -> `^0.12.2`
   - `path`: `^1.9.1` (유지)
   - `path_provider`: `^2.1.5` -> `^2.1.6`
   - `google_mlkit_image_labeling`: `^0.14.1` -> `^1.0.3`
   - `google_mlkit_object_detection`: `^0.15.0` -> `^1.0.3`
   - `flutter_lints`: `^6.0.0` (유지)

3. **코드 마이그레이션 및 플랫폼(Android/iOS) 설정 업데이트**
   - `lib/camera_view_page.dart`: `const CameraView({super.key, ...})` 생성자 및 `if` 문 중괄호 등 린트 규칙 개선 (강의용 스타터 스텁 코드는 유지)
   - `android/gradle/wrapper/gradle-wrapper.properties`: Gradle `8.12` -> `9.5.0`
   - `android/settings.gradle.kts`: AGP `8.7.3` -> `9.3.1`, Kotlin `2.1.0` -> `2.4.20`
   - `android/app/build.gradle.kts`: AGP 9 내장 Kotlin 지원에 맞춰 `id("kotlin-android")` 제거, `JavaVersion.VERSION_17` 및 `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }` 적용
   - `ios/Podfile`: ML Kit 최신 버전 호환을 위해 iOS 배포 타깃을 `platform :ios, '15.0'`으로 활성화

4. **정적 분석(`flutter analyze`) 결과**
   - 컴파일 오류(error): **0건**
   - 강의 스타터 템플릿의 미구현 스텁/미사용 import 경고(warning 19건) 및 Flutter 3.47+ `material.dart` deprecation 안내(info 7건)만 존재

## 2025-05-31
1. 프로젝트 의존성 최신화 
2. 빌드시 win32 오류 관련 수정 
3. android 폴더 최신화 