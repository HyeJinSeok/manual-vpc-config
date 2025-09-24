# VPC 수동 생성 가이드

AWS VPC 환경에서 퍼블릭/프라이빗 서브넷을 구성하고, EC2 인스턴스를 연동하는 과정을 정리한 가이드다.

퍼블릭 서브넷은 외부 인터넷과 직접 통신할 수 있고, 프라이빗 서브넷은 NAT 게이트웨이를 통해 제한적으로 외부로 나간다.

기록일: 2025.04.07

<br>

## < 개요 >

처음 EC2를 만들 때 가장 중요한 건 **이 인스턴스가 어떤 네트워크에 속할지**를 지정하는 것이다.

그걸 정해주는 게 바로 **서브넷**이고, 퍼블릭이냐 프라이빗이냐에 따라 외부 통신 여부가 달라진다.

<br>

### 📌AWS VPC 생성 순서

```
1. VPC 만들기

2. 서브넷 만들기 (퍼블릭/프라이빗)

3. 인터넷 게이트웨이(IGW) 만들고 VPC에 연결하기

4. 라우팅 테이블 만들고 서브넷에 연결하기

5. NAT Gateway 만들기 (퍼블릭 서브넷에)

6. 보안 그룹/키 페어 만들기

7. 마지막에 EC2 인스턴스 생성 → 서브넷 선택하기
```

<br>

## 1. VPC 만들기

<br>

<img src="images/vpc1.png" alt="VPC Diagram" width="700"/>

• **VPC만**: 수작업 구성으로 관련된 서브넷, 라우팅 테이블, 인터넷 게이트웨이 등 만들어야 함

• **VPC 등**: VPC와 함께 기본 네트워크 리소스를 세트로 자동 생성해 줌

<br>

## 2. 서브넷 만들기

<br>

<img src="images/vpc2.png" alt="VPC2" width="500"/>

<img src="images/vpc3.png" alt="VPC3" width="900"/>

• 어떤 VPC에 속할 서브넷인지 VPC ID를 지정하고, 서브넷 이름을 붙임

• 가용 영역(AZ, 여기선 ap-northeast-2a)을 선택해서 리소스 배치 위치를 정함

• CIDR 블록(10.0.0.0/20)을 입력해서 서브넷의 IP 대역을 할당함

<br>

## 3. IGW 만들고 VPC에 연결하기

<br>

<img src="images/vpc4.png" alt="VPC4" width="800"/>

<img src="images/vpc5.png" alt="VPC5" width="1000"/>

<img src="images/vpc6.png" alt="VPC6" width="800"/>

• IGW 생성 직후에는 “VPC에 연결”을 눌러 특정 VPC와 묶어 줌

• 연결 완료되면 VPC 화면에서 “네트워크 연결 → ce-19-igw”처럼 표시됨

<br>

## 4. 라우팅 테이블 만들고 서브넷에 연결하기

<br>

<img src="images/vpc8.png" alt="VPC8" width="900"/>

<img src="images/vpc9.png" alt="VPC9" width="900"/>

• 외부 인터넷 통신을 위해 **0.0.0.0/0 → IGW** 경로를 새로 추가함

• 이 라우팅 테이블을 퍼블릭 서브넷과 연결해 외부 통신과 연결함

<br>

## 5. NAT Gateway 만들기

<br>

1\. NAT 게이트웨이 생성

&ensp; ∘ 서브넷 선택: 퍼블릭 서브넷 <br> &ensp; ∘ **탄력적 IP(=EIP)** 할당

2\. 프라이빗 라우팅 테이블 수정

&ensp; ∘ 기본 10.0.0.0/16 → local 유지 <br> &ensp; ∘ 외부 통신용 경로 추가: **0.0.0.0/0 → NAT 게이트웨이**

<br>

## 6. EC2 보안 그룹/키 페어 만들기

<br>

### < MobaXterm에서 AWS 연동시키기 >

<img src="images/vpc10.png" alt="VPC10" width="900"/>

• Remote host == Public IP

• Specific username에 ubuntu 선택

• SSH와 통신

• SSH browser type == None

• Use private key에서 **pem key 파일** 선택

<br>

## 7. EC2 인스턴스 생성 → 서브넷 선택하기

<br>

<img src="images/vpc11.png" alt="VPC11" width="1000"/>

• 보안 그룹은 EC2 인스턴스의 가상 방화벽 역할을 함

• 외부에서 들어오는 트래픽을 제어하는 게 **인바운드 규칙**

• 여기서는 SSH(22번 포트) 와 HTTP(80번 포트) 를 열어둔 상태임

<img src="images/vpc12.png" alt="VPC12" width="700"/>

• 인스턴스가 속할 VPC를 지정함

• 퍼블릭 서브넷인지 프라이빗 서브넷인지도 골라야 함

• 퍼블릭 서브넷에 두는 경우엔 **“활성화”를 선택**해야 외부에서 접속 가능

• 새 보안 그룹을 만들거나 기존 보안 그룹을 선택

<br>

## 🔥트러블 슈팅

<br>

### < Private Subnet이 IGW에 연결되는 상황 >

<img src="images/vpc13.png" alt="VPC13" width="900"/>

<img src="images/vpc14.png" alt="VPC14" width="900"/>

• 퍼블릭 라우팅 테이블에 IGW를 연결했더니, 프라이빗 서브넷도 같은 라우팅 테이블에 묶여버림

• 프라이빗이 사실상 퍼블릭처럼 동작하는 상황 발생

• **라우팅 테이블을 퍼블릭/프라이빗 구분 없이 하나만 만들어서 모든 서브넷이 공유하게 된 것**

<br>

### < Private Subnet을 별도의 라우팅 테이블로 분리하기 >

<img src="images/vpc15.png" alt="VPC15" width="700"/>

<img src="images/vpc16.png" alt="VPC16" width="1000"/>

<img src="images/vpc17.png" alt="VPC17" width="700"/>

• 퍼블릭 라우팅 테이블 → 0.0.0.0/0 → IGW

• 프라이빗 라우팅 테이블 → 0.0.0.0/0 → NAT 게이트웨이 (혹은 외부 경로 없음)

<br>

### ⚠️ 주의사항

\- 게이트웨이는 라우팅 테이블에 종속된다.

\- VPC를 삭제하려면 안에 포함된 인스턴스도 먼저 지워야 한다.

\- **VPC 삭제 시** 서브넷, 라우팅 테이블, IGW 모두 함께 삭제된다.