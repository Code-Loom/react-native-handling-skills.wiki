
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
```
error Failed to build iOS project. We ran "xcodebuild" command but it exited with error code 65. To debug build logs further, consider building your app with Xcode.app, by opening LearnReactNative.xcodeproj.
```

### 4. Brew update error
* https://sas-study.tistory.com/486
* home brew update를 진행하고자 brew update 명령문을 날리는 순간 에러 발생 

[Error message]
```
homebrew-core is a shallow clone.
To brew update, first run:
  git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
This command may take a few minutes to run due to the large size of the repository. This restriction has been made on GitHub's request because updating shallow clones is an extremely expensive operation due to the tree layout and traffic of Homebrew/homebrew-core and Homebrew/homebrew-cask. We don't do this for you automatically to avoid repeatedly performing an expensive unshallow operation in CI systems (which should instead be fixed to not use shallow clones). Sorry for the inconvenience!
```
위와 같은 에러 메시지를 뱉어냈다.

[Solution]
```
git -C /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core fetch --unshallow
``` 

* 해당 명령어를 terminal cli 에 입력하고 brew update 명령어를 입력했더니 무사히 진행

