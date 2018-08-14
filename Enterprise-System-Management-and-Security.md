## 1. Personal Computing vs Enterprise Computing  
### [ Don't I just trust what Apple, Microsoft, and the other guys tell me?]  
vendor들은 세 가지의 이유에서 업데이트를 한다
 1. feature enhancements
 2. bugs
 3. vulnerabilities - 중요; vendor들은 자신들의 products가 좀 더 안전했으면 하기 때문

우리는 업데이트가 시스템에 부정적인 영향을 미치지 않는지를 알기 위해 기다려야한다.  
Microsoft, Apple, Linux 등의 vendor들도 이전에 예상하지못한 issue들로 인해서 업데이트를 취소하고 되돌린적이 있다.  
vendor들이 하는 "이 Operating System은 바이러스에 걸리지 않는다"는 등의 말에 속지 마라.  
CVEs(Common Vulnerabilities and Exposures)은 vendors 또는 industry가, 어떤것들이 취약점으로 밝혀졌는지를 알려주기위해 만든 set of releases(즉, known vulnerabilities.)  
좋은 system management는 the entirety of a system, the users of a system, how the system is used를 고려한다.  
"It's up to YOU to decide what you need to do for your own systems, home or enterprise!"  

### [ What is Personal Computing? ]  
Personal or consumer computing is based off convenience NOT necessity.
### [ What is Enterprise Computing? ]  
Enterprise computing is based off of necessity NOT convenience.  
Personal computing에서는 편리함에 focus가 되어있었고, cost등은 일반적으로 크게 고려되지 않는다.  
그러나 Enterprise computing에서는 아래와 같은 것들이 고려되어야 한다.
1. Reliability - How much does this device need supported?  
참고: MTBF(Mean Time Between Failures;디지털 장비를 처음 사용할 때부터 그 수명이 다해 사용할 수 없게 될 때까지 걸리는 평균시간의 통계적인 값. 부품, 장치 혹은 컴퓨터시스템 등의 신뢰성(信賴性)을 나타낼 때에 사용하며 이것이 길수록 신뢰성이 높은 것으로 된다.)  
2. Scalability - Do I have to buy more of this?
3. Manageability - Can it integrate? Can I manage it?
4. Cost - Can we afford not to do the 2 points above?  

### [ What Roles are there in System Management? ]  
System administration 안에는 다양한 영역이 있다.  
Common tasks are understood by every system administrator to make their systems run effectively.

### [ What is Going to Prepare Me for Practical System Management? ]  
Knowledge of our systems
1. System knowledge - RAM, CPU, processing power, how it integrates with the network 등
2. How the user is using the system
3. How the system runs - This dives into performance
4. Security  

System management는 매우 넓은 영역이기 때문에, if we are going to get ahead, constant learning is absolutely key.

## 2. An introduction to networking  
### [ Why Do We Need to Learn Networking? ] 
항상 연결되어있어야하고 fail해서는 안되는 시스템은 wireless를 사용할 수 없다. wireless는 간섭을 받을 수 있다.
Open wireless networks는 can't separate users이기 때문에 inherently insecure.  
3 primary security considerations need analysis are following 1, 2, 3
1. Keep outsiders out  
  : Those people who don't belong somewhere should be kept out.  
  : Technology such as Firewalls, Access Control Lists(ACLs), Virtual Local Area Network(Virtual LAN or VLAN for short.)  
2. Keep insiders out
  : Even though they are a part of the organization, we still have the system segmented all from each other.  
  : 예를 들어, 우리 대학의 학생(part of the organization)이지만 our secure grading system에는 접근할 수 있어서는 안된다.  
  : Technology such as Firewalls, Access Control Lists(ACLs), Virtual Local Area Network(Virtual LAN or VLAN for short.)  
3. Keep insiders in
  : This is another area where we're trying to protect users in general.  
  : What we need to make sure is that any off stream device cannot affect the security of any downstream device.  
  : Technology such as Firewalls, Access Control Lists(ACLs), Virtual Local Area Network(Virtual LAN or VLAN for short.)  
  : Keep in mind that security is only as good as the upstream devices - meaning if a firewall is compromised, doesn't matter if you have these technologies or not.  

### [ Addressing ]
편지를 보낸다고 가정했을때, 우리는 unique한 sending address와 receiving address가 필요하다.  
every different hosts need unique address.  
address에는 physical(MAC;Media Access Control) address와 logical address가 있다.  
<MAC address>
  - globally unique identifier
  - 48-BIT, 12hex(예를들어, 00-09-5B-36-C2-93)
  - first 6 character은(위의 예에서 00-09-5B) unique to the manufacturer(IEEE에서 부여받은 것)
  - last 6 character은 그 network board에 assign된 unique한  숫자.  

physical address는 network interface에 hardwired되어있고, logical address는 우리가 assign할 수 있기 때문에, 우리가 사용할 때는 physical address가 아니라 logical address를 이용한다.  
IP(Internet Protocol)을 사용한다면 IP address를 assign할 수 있고, IPX(Internetwork Packet Exchange)를 사용한다면 IPX address를 assign할 수 있다.  
The network deals with the MAC address only. 따라서 우리는 IP address를 MAC address로 resolves해줄 시스템을 필요로 하고, IP network에서는 이를 ARP(Address Resolution Protocol)를 이용해서 한다. 그 과정은 다음과 같다.  
  1. 네트워크환경에서 임의의 호스트가 다른 호스트에게 데이터를 전송하기 위해서는 수신하는 호스트의 IP address와 MAC address를 모두 알아야함
  2. 수신 호스트의 MAC address는 송신 호스트의 내부 정보로는 알 수 없음
  3. 수신 호스트의 IP address를 이용하여 수신 호스트의 MAC address를 얻어야함
  4. ARP를 이용해 모든 hosts에게 해당 IP주소를 가진 host가 자신의 MAC address를 보내라고 broadcast
  5. 해당 host가 자신의 MAC address를 돌려 보내면 우리는 해당 IP address의 MAC address를 알 수 있게 되는 것.  

### [ Subnetting ]
예를 들어,  
192.168.3.55/24 에서 24는 subnet mask를 가리킨다.  
255.255.255.0를 2진법으로 나타내면 11111111.11111111.11111111.00000000 이고, 여기서 1은 총 24개로 위의 192.168.3.55/24의 24가 이를 의미한다.  
router는 network를 찾아내기 위해 IP address와 subnet mask를 논리적 AND 연산을 한다.  
즉,  
11000000.10101000.00000011.00110111과  
11111111.11111111.11111111.00000000을 AND하면  
11000000.10101000.00000011.00000000이 되므로  
192.168.3.0으로 network를 알아낼 수 있다.

### [ Network Addressing and Subnetting Explained from Cisco ]
networks에는 A부터 E까지 5개의 classes가 있다. 이 문서에서는 Class A, B, C에 대해서만 다룰 것이다.(Class D와 E는 reserved이고 이 문서가 다루고자하는 범위에서 벗어나기 때문)