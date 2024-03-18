
### 1. NodeJS 설치 버전 이슈 및 트러블 슈팅 
* React Native needs Node.js >= 18. You're currently on version v16.10.0. Please upgrade Node.js to a supported version and try again

[Reference]
* https://okky.kr/questions/1482202
* https://nodejs.org/en/blog/release/v18.17.0

### 2. MacOS Ruby 버전 관리
* https://deku.posstree.com/ko/react-native/install-on-mac/
* mac os ruby version 확인
* https://dololgun.github.io/macos/mac-ruby-reinstall/

### 3. 빌드 에러
[Error message]
```bash
echo "error Failed to build iOS project. We ran "xcodebuild" command but it exited with error code 65. To debug build logs further, consider building your app with Xcode.app, by opening LearnReactNative.xcodeproj."
```

### 4. Brew update error
* https://sas-study.tistory.com/486
* home brew update를 진행하고자 brew update 명령문을 날리는 순간 에러 발생 

[Error message]
```bash
homebrew-core is a shallow clone.
To brew update, first run:
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
This command may take a few minutes to run due to the large size of the repository. This restriction has been made on GitHub's request because updating shallow clones is an extremely expensive operation due to the tree layout and traffic of Homebrew/homebrew-core and Homebrew/homebrew-cask. We don't do this for you automatically to avoid repeatedly performing an expensive unshallow operation in CI systems (which should instead be fixed to not use shallow clones). Sorry for the inconvenience!
```
위와 같은 에러 메시지를 뱉어냈다.

[Solution]
```bash
git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
```
해당 명령어를 terminal cli 에 입력하고 brew update 명령어를 입력했더니 무사히 진행

### 5. Brew 버전 확인

```bash
leekyunghee@leekyungheeui-MacBookPro ~ lecture/#17-kyunghee ●✚  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
remote: Enumerating objects: 683064
remote: Enumerating objects: 690519
remote: Enumerating objects: 1427541, done.
remote: Counting objects: 100% (1427395/1427395), done.
remote: Compressing objects: 100% (427721/427721), done.
remote: Total 1419593 (delta 1003770), reused 1403979 (delta 988690), pack-reused 0
Receiving objects: 100% (1419593/1419593), 375.84 MiB | 7.89 MiB/s, done.
Resolving deltas: 100% (1003770/1003770), completed with 6678 local objects.
From https://github.com/Homebrew/homebrew-core
   c93beb1f4ef..ed6f0dce016  master     -> origin/master
 leekyunghee@leekyungheeui-MacBookPro ~ lecture/#17-kyunghee ●✚ git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-cask fetch --unshallow
remote: Enumerating objects: 654108, done.
remote: Counting objects: 100% (654098/654098), done.
remote: Compressing objects: 100% (184464/184464), done.
remote: Total 648358 (delta 474775), reused 636239 (delta 463264), pack-reused 0
Receiving objects: 100% (648358/648358), 250.29 MiB | 9.59 MiB/s, done.
Resolving deltas: 100% (474775/474775), completed with 4264 local objects.
From https://github.com/Homebrew/homebrew-cask
   6de6a62f36c..f394f4a9659  master     -> origin/master
```

[Error message]
```bash
homebrew-core is a shallow clone. homebrew-cask is a shallow clone.
```

[Solution]
* homebrew-core is a shallow clone 에러 해결.
* https://sas-study.tistory.com/486

### 6. Ruby 설치 시 rbenv를 통해서 설치 해야 함
* https://mac-user-guide.tistory.com/173

[Solution]
* 설치 가능 버전 확인 rbenv install -l

### 7. Ruby 설치 완료
* rbenv versions
* https://chosunghyun18.tistory.com/12
* https://mac-user-guide.tistory.com/173

### 8. Make 부터 상당히 시간이 오래 걸림

### 9. 진행 중

### 10. Mac OS Sonoma 업데이트 후 brew install cocopods
[Solution]
* pod --version 으로 확인 필요

### 11. Xcode update
-> 15.2

### 12. Run error
Default simulator check
[Error message]
```bash
info Found Xcode project "LearnReactNative.xcodeproj" error No simulator available with name "iPhone 14". info Run CLI with --verbose flag for more details. error Command failed with exit code 1.
```

[Solution]
* https://github.com/react-native-community/cli/issues/1702

### 13. Build failed
[Error message]
```bash
error Failed to build iOS project. We ran "xcodebuild" command but it exited with error code 65. To debug build logs further, consider building your app with Xcode.app, by opening
```

[Solution]
Showing Recent Issues :
* Unable to load contents of file list: '/Target Support Files/Pods-LearnReactNative/Pods-LearnReactNative-resources-Debug-input-files.xcfilelist'
* Pod 위치에서 update 