
# DPMiner : Mining Repository Tool
### DPMiner는 결함 예측에 필요한 다양한 데이터를 하나의 프로그램으로 수집 할 수있는 통합 프레임 워크입니다.

**![](https://lh5.googleusercontent.com/bwjMBR5oG7lcSKPQsph9GTpT0OFa-JPFMTpQON_umhxzaqj4TEAMlBIVVyeeTjHe4XPRiZFhegHSqBpBSh7qzhZwsWsDu12_WY-TuDAJLae__nowPoRHhQU52irbmk4wB1YIRRs)**

## Contents of DPMiner

- [What is DPMiner](#what-is-DPMiner)
- [How to build Gradle](#how-to-build-Gradle)
- [Options](#options)

## What is DPMiner 

### 1. Repository list

![](https://lh4.googleusercontent.com/zYPwBbqpRVcsT3Qwl737KN8pncUSuIILx60DHDbR1gk-4vSwfJn8SWD5C1oxDIMg9HFH2DD5-0inKeiry8hS-9xMtOdUshfl38RWKwbAH29z_jkzJP32Q7kCrOrWbBEvC65tCv9InzU)

사용자가 원하는 조건에 맞는 레파지토리 URL 리스트를 버전 관리 시스템 및 오픈 소스 저장소인 깃허브에서 추출한다. 

URL 리스트를 추출하기 위해서 GitHub REST API 중 Search API를 사용한다. 깃허브에서 제공하는 Search API는 조건에 대한 정보를 쿼리 형식으로 송신을 하면 한 페이지에 100개의 레파지토리 URL 목록을 수신 받는다. 본 프레임워크는 여러 개의 쿼리를 통해 한 쿼리당 100개씩 레파지토리 URL 목록을 수집하여 조건에 해당하는 리파지토리 URL 을 수집한다. 


> 사용 가능한 조건 
>
> - commit Count Base
> - recent Date
> - fork Number
> - language Type
> - author Token


### 2. Patch

![](https://lh3.googleusercontent.com/2HEAr6r_uE5EUV_0hnG4AfYsQOlQZxbG25q-jAl34SPbb5m6X60TXM0dZV71UR_IJUpgG-BczbNfxllgOlJi0UQm8iUghbY0CU3jpyn9Tus1SA0LXWOiT6CHZjvL5oG56cBMMQ2ttyo)

패치는 버그 수정 커밋 (BFC)을 수집하는 기능입니다. 버그 수정 커밋 (BFC)을 수집하는 방법은 세 가지가 있습니다.

* **Jira**

  Jira는 이슈 트래킹 시스템으로, 이슈의 성격을 나타내는 레이블과 진행 상황을 나타내는 status(상태)를 사용하여 각각의 이슈를 관리 합니다. 이슈 중에서 버그 레이블이 붙고 status의 상태가 close인 경우, 해당 이슈는 버그가 해결되었다는 의미이기 때문에 이를 bug fix commit라 가정하고 해당 커밋을 들을 수집합니다.
  

* **GitHub Issue**

  GitHub는 가장 많이 사용되고 있는 버전 관리 도구로 효율적인 프로젝트 관리를 위한 이슈 기능을 제공합니다. 또한 버전 업그레이드나 결함 발견, 기능 개선 등에 레이블을 할당하여서 레이블 별로 관리 할 수 있도록 도와 줍니다. 문제가 아직 해결되지 않을 경우 열림, 해결된 상태이면 닫힘으로 표시됩니다. 해당 프레임워크에서는 레이블은 버그이고, 해결된 상태를 나타내는 닫힘 상태를 bug fix commit으로 간주하여 해당 commit 들을 수집 합니다.

  

* **Commit message**

  커밋 메시지는 유지 보수와 협업을 효율적으로 하기 위해서 각 커밋의 중요한 keyword를 활용해서 기록합니다. 기본적으로 bug를 수정한 커밋일 경우 bug와 fix가 keyword로 들어가 있을 것이라 가정하고, 해당 commit hash를 수집 합니다. 만약 -l 옵션으로 사용자가 특정 키워드를 입력 값으로 주었다면, commit message에 사용자가 입력한 keyword가 있는 commit를 수집합니다.

### 3. BIC

![](https://lh3.googleusercontent.com/snJMhnNZigWXnEZgN7ThanUpe5bFGsSDShlRB_4Lzl7KgWM7yZdwxK6n3jmibYdU10hmIdHPsQ1sE8gTEBHLxkPDLj1alrWDcrJoIbd5vIu2XxtUxVLTqfNEdBeKE1qd1gnXjJPv6Uk)

Patch에 해당되는 BFC (Bug Fix Commits) 를 수집한 뒤, BFC에 대하여 SZZ알고리즘을 적용하여 BIC(Bug Introducing Commits) 를 수집한다. 본 프레임워크는 2개의 SZZ 알고리즘은 제시한다. 

- **B-SZZ**
  
  B-SZZ 알고리즘은 버그를 수정한 커밋의 수정된 라인에 git blame을 실행하여 버그가 유입된 커밋을 찾는 알고리즘이다.

  

- **AG-SZZ**

  AG-SZZ 알고리즘은 Annotation Graph를 이용하여 빈 라인 수정, format 변화, 주석 수정 그리고 너무 많은 파일을 한번에 수정하는 이상치(outlier) BFC를 제거한다. 제일 처음의 커밋부터 결함 수정 정보가 들어 있는 커밋까지 Annotation Graph를 만들고, 결함을 수정한 라인에 대하여 DFS알고리즘을 적용하여 결함 유발 라인을 찾아낸다

  

### 4. Metic

![](https://lh6.googleusercontent.com/WU16C8pIyqoshlu-GoXm7u4lqq7-xLOjSp84rq15vUHPNbsD0ySlDot0g_dcctTgUjmtX08asTkZ75bzyeCMhIBNEh7976iB-Sw3XrQl2ZFIsR8dYEveSZYxp-eZockRlClOqTRpb10)

메트릭은 결함 예측을 위한 소스 코드의 정보이다. 

* **Characteristic Vector**<br>소스 코드의 구조 변화를 나타내는 메트릭.

* **Bag of Words**<br>소스 코드와 커밋 메시지에서 문장을 단어 단위로 해체 한 후 단어의 출현 빈도수를 측정하는 메트릭

* **Meta data**<br>개발자의 경험 등 기존의 결함 예측 논문에서 결함 발생과 연관이 있다고 증명된 메트릭. 

  EX) 수정된 라인, 추가된 라인, 삭제된 라인, 수정된 chunk.... 



## Options
### Common options 

| Option | Description |
|:------:|:-----------:|
|   `-i*`   |  input path |
|   `-o*`   | output path |
* \* : `-i` and `-o`  are required.

### 1. Repository list

*Command* : `findrepo`

| Option |    Description    |   usage  | 
|:------:|:-----------------:|:--------:|
|   `-c`   |    create Date    |-c 2019-01-01..2020-01-15| 
|   `-cb`  | commit Count Base |-cb less500 -cb over500|
|   `-d`   |    recent Date    |-d 2019-01-01..2020-06-30|
|   `-f`   |      fork Num     |-f 10..200|
|   `-l`   |   language Type   |-l java|
| `-auth*` |     auth Token    |-auth "Auth Token"|
| `-o*`    |     output path   |-o /Users/Desktop/repository|
* \* : `-auth` and `-o*` are required.

<pre><code>findrepo -o /Users/Desktop/repository -l java -auth "Auth Token" 
findrepo -o /Users/Desktop/repository -c 2019-01-01..2020-01-15 -f 10..200 -auth "Auth Token"
findrepo -o /Users/Desktop/repository -d 2019-01-01..2020-06-30 -cb over500 -auth "Auth Token"
</code></pre>

### 2. Patch

*Command* : `patch`


| Option |               | Option |                                 |
|:------:|:-------------:|:------:|:-------------------------------:|
|  `-ij`  |    jira url   |  `-jk*`  |           jira keyword          |
|  `-ik`  |     commit message   |   `-k`   | bug keyword (default : bug,fix) |
|  `-ig`  | github issue |   `-l`   | issue bug label (default : bug) |
* One of `-ij`, `-ik` and `-ig` is mandatory
* \* : `-jk` is required when using option `-ij`.

###### Jira example
<pre><code>//patch -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key"
patch -i https://github.com/apache/juddi -o /Users/Desktop/juddi/patch -ij -jk JUDDI </code></pre>
###### Github example (-l option)
<pre><code>//patch -i "Github URL" -o "local directory path"/"ProjectName"/patch -ig -l "issue keyword"
patch -i https://github.com/apache/camel-quarkus -o /Users/Desktop/camel-quarkus/patch -ig 
patch -i https://github.com/google/guava -o /Users/Desktop/camel-quarkus/patch -ig -l type=defect
</code></pre>
###### Commit message example (-k option)
<pre><code>//patch -i "Github URL" -o "local directory path"/"ProjectName"/patch -ik -k "bug keyword"
patch -i https://github.com/facebook/facebook-android-sdk -o /Users/Desktop/juddi/patch -ik
patch -i https://github.com/facebook/facebook-android-sdk -o /Users/Desktop/juddi/patch -ik -k help </code></pre>

### 3. BIC

*Command* : `bic`
(Same with patch option table)

|  SZZ Option  |    Description   |
|:--------:|:----------------:|
|  `-z BSZZ` |     Git Blame (default)   |
| `-z AGSZZ` | Annotation Graph |
- `-z` option is not required.

###### Jira example (BSZZ)
<pre><code>//bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key" -z "SZZ Mode"
bic -i https://github.com/apache/juddi -o /Users/Desktop/juddi/patch -ij -jk JUDDI</code></pre>
</code></pre>
###### Github example (BSZZ)
<pre><code>//bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ig -l "issue keyword"
bic -i https://github.com/google/guava -o /Users/Desktop/camel-quarkus/patch -ig -l type=defect</code></pre>
###### Commit message example (BSZZ)
<pre><code>//bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ik -k "bug keyword"
bic -i https://github.com/facebook/facebook-android-sdk -o /Users/Desktop/juddi/patch -ik </code></pre>
###### AG-SZZ and B-SZZ example (Jira)
<pre><code>//bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key" -z BSZZ
bic -i https://github.com/apache/juddi -o /Users/Desktop/juddi/patch -ij -jk JUDDI
bic -i https://github.com/apache/juddi -o /Users/Desktop/juddi/patch -ij -jk JUDDI -z BSZZ

//bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key" -z AGSZZ
bic -i https://github.com/apache/juddi -o /Users/Desktop/juddi/patch -ij -jk JUDDI -z AGSZZ</code></pre>

 

### 4. Metric

*Command* : `metric`

|  Option  |    Description   |
|:--------:|:----------------:|
|  `-bp*` |     bic csv file path   |
- The metric can only be collected using file BIC_BSZZ.csv
###### Metric example
<pre><code> //metric  -i "Github URL" -o "local directory path"/metric -bp "BIC file path"/BIC_BSZZ_"ProjectName.csv"
metric  -i https://github.com/apache/juddi -o /Users/Desktop/metric -bp /Users/Desktop/BIC_BSZZ_juddi.csv </code></pre>
