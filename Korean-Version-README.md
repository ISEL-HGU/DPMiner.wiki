
# DPMiner : Mining Repository Tool
### DPMiner는 결함 예측에 필요한 다양한 데이터를 하나의 프로그램으로 수집 할 수있는 통합 프레임 워크입니다.

**![](https://lh5.googleusercontent.com/bwjMBR5oG7lcSKPQsph9GTpT0OFa-JPFMTpQON_umhxzaqj4TEAMlBIVVyeeTjHe4XPRiZFhegHSqBpBSh7qzhZwsWsDu12_WY-TuDAJLae__nowPoRHhQU52irbmk4wB1YIRRs)**

## Contents of DPMiner

- [What is DPMiner](#what-is-DPMiner)
- [How to build Gradle](#how-to-build-Gradle)
- [Options](#options)

## What is DPMiner 

### 1. Repository list

> Possible conditions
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



## How to build Gradle
<pre><code> $ ./gradlew distZip </code></pre>
or
<pre><code> $ gradle distZip </code></pre>
- 위의 command를 실행한 후, DPMiner.zip를 unzip 합니다. -> unzip "build/distributions/DPMiner.zip"
- Executable file이 build/distributions/DPMiner/bin에 생성됩니다.
- 그곳에 두개의 executable files이 있는데, 하나는DPMiner.bat이고 또 다른 하나는 DPMiner입니다.
  Window용: DPMiner.bat    Linux or Mac OS용: DPMiner.

만약 gradlew를 사용하서 build하는데 문제가 있다면, 아래의 명령어를 입력해주세요.
<pre><code>$ gradle wrap</code></pre>


## Options
### Common options 

| Option | Description |
|:------:|:-----------:|
|   `-i*`   |  input path |
|   `-o*`   | output path |
* \* : `-i` and `-o`  are required.

### 1. Repository list

*Commend* : `findrepo`

| Option |    Description    |
|:------:|:-----------------:|
|   `-c`   |    create Date    |
|   `-cb`  | commit Count Base |
|   `-d`   |    recent Date    |
|   `-f`   |      fork Num     |
|   `-l`   |   language Type   |
| `-auth*` |     auth Token    |
* \* : `-auth` is required.

<pre><code> findrepo -l java -auth "Auth Token" </code></pre>
### 2. Patch

*Commend* : `patch`


| Option |               | Option |                                 |
|:------:|:-------------:|:------:|:-------------------------------:|
|  `-ij`  |    jira url   |  `-jk*`  |           jira keyword          |
|  `-ik`  |     commit message   |   `-k`   | bug keyword (default : bug,fix) |
|  `-ig`  | github issue |   `-l`   | issue bug label (default : big) |
* One of `-ij`, `-ik` and `-ig` is mandatory
* \* : `-jk` is required when using option `-ij`.

###### Jira example
<pre><code> //patch -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key"
patch -i https://github.com/apache/juddi -o /Users/Desktop/juddi/patch -ij -jk JUDDI </code></pre>
###### Github example (-l option)
<pre><code> //patch -i "Github URL" -o "local directory path"/"ProjectName"/patch -ig -l "issue keyword"
patch -i https://github.com/apache/camel-quarkus -o /Users/Desktop/camel-quarkus/patch -ig 
patch -i https://github.com/google/guava -o /Users/Desktop/camel-quarkus/patch -ig -l type=defect
</code></pre>
###### Commit message example (-k option)
<pre><code> //patch -i "Github URL" -o "local directory path"/"ProjectName"/patch -ik -k "bug keyword"
patch -i https://github.com/facebook/facebook-android-sdk -o /Users/Desktop/juddi/patch -ik
patch -i https://github.com/facebook/facebook-android-sdk -o /Users/Desktop/juddi/patch -ik -k help </code></pre>

### 3. BIC

*Commend* : `bic`
(Same with patch option table)

|  SZZ Option  |    Description   |
|:--------:|:----------------:|
|  `-z BSZZ` |     Git Blame (default)   |
| `-z AGSZZ` | Annotation Graph |
- `-z` option is not required.

###### Jira example (BSZZ)
<pre><code>  //bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key"</code></pre>
###### Github example (BSZZ)
<pre><code>  //bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ig -l "issue keyword"</code></pre>
###### Commit message example (BSZZ)
<pre><code>  //bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ik -k "bug keyword"</code></pre>
###### AG-SZZ and B-SZZ example (Jira)
<pre><code> //bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key" -z BSZZ
 //bic -i "Github URL" -o "local directory path"/"ProjectName"/patch -ij -jk "Jira Key" -z AGSZZ</code></pre>
 

### 4. Metric

*Commend* : `metric`

|  Option  |    Description   |
|:--------:|:----------------:|
|  `-bp*` |     bic csv file path   |
- The metric can only be collected using file BIC_BSZZ.csv
###### Metric example
<pre><code> //metric  -i "Github URL" -o "local directory path"/metric -bp "BIC file path"/BIC_BSZZ_"ProjectName.csv"
metric  -i https://github.com/apache/juddi -o /Users/Desktop/metric -bp /Users/Desktop/BIC_BSZZ_juddi.csv </code></pre>