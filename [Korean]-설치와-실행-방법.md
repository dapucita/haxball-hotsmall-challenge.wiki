_This manual is written in Korean._
# 설치와 실행 방법

출시된 버전을 설치하거나 직접 소스코드를 빌드하여 봇을 실행할 수 있습니다.

이 문서에서는 직접 소스코드를 다운로드하고 빌드하여 실행할 것입니다.

_이 문서에서 사용된 환경 : Windows 10 64bit_

# Step 1 : 다운로드 및 압축해제

![1](https://user-images.githubusercontent.com/45658904/98266861-1fabaa00-1fce-11eb-8957-f4be6f468fe5.PNG)

.zip 압축파일을 다운로드하여 압축해제 하세요.

소스코드 압축파일은 [첫 화면](https://github.com/dapucita/haxball-hotsmall-challenge)에서 다운로드할 수 있습니다.

원하는 경로에서 압축해제해도 되지만 편리하게 작업하기 위해 간편한 경로를 사용하는 것을 추천합니다.

_이 문서에서 사용된 경로 : c:\hotsmallbot_

# Step 2 : Node.js 설치하기

![2](https://user-images.githubusercontent.com/45658904/98266891-2803e500-1fce-11eb-8b01-1445378d6d8f.PNG)

봇을 실행하기 위해서는 `Node.js`를 설치해야 합니다.

[Node.js 웹사이트](https://nodejs.org/ko/)에서 LTS 버전(14.x 등)을 다운로드하여 설치하세요.

# Step 3 : # 명령 프롬프트(cmd) 실행 및 경로이동

흔히 명령 프롬프트라고 불리우는 콘솔 창(cmd)을 열고 앞에서 압축해제하였던 경로로 이동하세요.

아래와 같이 `cd` 명령어를 사용해 이동할 수 있습니다.

> cd c:\hotsmallbot

__만약 C드라이브 대신 D, E와 같은 다른 드라이브에 압축해제하였다면 cd 명령어를 사용하기 전에, D: 혹은 E: 와 같은 방식으로 먼저 경로이동을 하여야 합니다._

명령 프롬프트를 닫아서는 안됩니다.

# Step 4 : # 필수 파일 설치하기

봇 구동을 위해 꼭 필요한 파일들을 설치해야 합니다.

명령 프롬프트에 아래와 같이 명령어를 입력합니다.

> npm install

시간이 다소 소요될 수 있습니다.

명령 프롬프트를 닫아서는 안됩니다.

# Step 5: # 봇 빌드하기

거의 다 됐습니다.

봇을 실행하기 위해선 처음 한 번은 빌드를 해야합니다.

명령 프롬프트에 아래와 같이 명령어를 입력합니다.

> npm run build
> 
시간이 다소 소요될 수 있습니다.

명령 프롬프트를 닫아서는 안됩니다.

# Step 6 : 봇 실행하기

이제 봇을 실행한 후 열고싶은 방의 정보를 입력하기만 하면 됩니다.

명령 프롬프트에 아래와 같이 명령어를 입력합니다.

> npm start

명령 프롬프트를 닫아서는 안됩니다.

# Step 7 : 방 열기

이제 방을 설정하고 열기 위해 봇이 필요한 정보를 물을 것입니다.

방을 열기 위해서는 `Token Key`가 꼭 필요합니다.

간편하게 [여기서](https://www.haxball.com/headlesstoken) `Token Key`를 얻을 수 있습니다.

![](https://user-images.githubusercontent.com/45658904/63107595-324c5480-bfc0-11e9-963a-37ec839ac142.PNG)

> Token obtained: "abcdefghijklmnopqrstuvwxyz"

위 페이지에서 `Token Key`가 발급되면 쌍따옴표 안의 내용만 복사하여 사용하면 됩니다.

설정을 다 마쳤으면 잠시 후 방이 개설되고 방 링크가 표시됩니다.

*문제가 있는 경우 다시 시도하세요.*

봇을 구동하고 방을 운영하는 동안 명령 프롬프트를 닫아서는 안됩니다.

