원본: [How To Create Token and Initial Coin Offering Contracts Using Truffle + OpenZeppelin](https://blog.zeppelin.solutions/how-to-create-token-and-initial-coin-offering-contracts-using-truffle-openzeppelin-1b7a5dae99b6)
[https://blog.zeppelin.solutions/how-to-create-token-and-initial-coin-offering-contracts-using-truffle-openzeppelin-1b7a5dae99b6]

# Truffle과 OpenZeppelin을 이용하여 토큰과 ICO용 contract를 생성하는 방법

_업데이트: 이 글은 OpenZeppelin v1.3.0 버전에 맞춰 수정했다._

_GUSTAVO·5월18일_

_이 글은 아래 환경에서 돌아간다._

```
- node@8.5.0
- truffle@^3.4.8
- ethereumjs-testrpc@^4.0.1
- zeppelin-solidity@1.3.0
```

토큰 컨트랙트가 뜨겁다. 토큰 대량 판매 소위 ICO(Initial Coin Offers)가 더 뜨거워지고 있다. 최근 암호 분야에서는 ICO 관점에서 많은 일 일어나고 있는데, 자신만의 코드를 한번 작성해보고 싶다면, 더이상 볼 것도 없다. 이 글에서 자신만의 토큰뿐만 아니라 ICO contract를 만드는 방법을 한단계씩 해보려고 한다. 그리고 몇가지 뛰어난 도구들의 도움도 받을 것이다.

_경고: 여기서 만든 코드를 실제 ICO에 사용해서는 안된다. 데모용으로만 사용해야 한다. 그러나 좋은 출발점은 된다._

이 강좌를 위해 [Truffle](http://truffleframework.com/)과 [OpenZeppelin](https://github.com/OpenZeppelin/zeppelin-solidity)을 사용할 것이다. Truffle은 스마트 컨트랙트와 탈중앙화 어플리케이션을 만들수 있 사실상의 프레임워크다. OpenZeppelin은 스마트 컨트랙트가 보안 모범 사례를 잘 준수하는 지를 광범위하게 잘 테스트하는 라이브러리이다. 작은 버그에도 비용을 치를 수 있는 스마트 컨트랙트 세상에서는 믿을만한 솔루션이 나와있는데도 새로운 코드를 만드는 것은 좋지 않다.

그리고 블록체인 노드로 [testrpc](https://github.com/ethereumjs/testrpc)를 사용할텐데, 빠르고 개발자 친화적이기 때문이다.

사이드 노트: 만약 이더리움 테스트넷이나 메인넷에서 컨트랙트를 실제로 생성해보고 싶다면 [Geth](https://geth.ethereum.org/)나 [Parity](https://parity.io/) 등을 이용해야 한다.

시작한다: npm과 node가 설치되어 있는 상태에서 터미널에 다음 명령어를 실행한다:

```
$ npm install -g ethereumjs-testrpc
$ npm install -g truffle
$ mkdir my-ico && cd my-ico
$ truffle init
$ npm install zeppelin-solidity
```

위의 명령어를 실행하면 많은 마술들이 벌어진다. 그러나 이 단계는 ICO 스마트 컨트랙트를 만들고 배포하는데 필요한 필수적인 설치 작업이다.

`zeppelin-solidity` 폴더가 `node_modules`에 만들어지는데, 그 안에 [OpenZeppelin library](https://github.com/OpenZeppelin/zeppelin-solidity/tree/master/contracts)의 스마트 컨트랙트 템플릿들이 모두 들어 있다.

비상 정지 메커니즘을 가지고 있는 간단한 토큰을 만들려고 한다. 즉 토큰 전송을 일시 중지할 수 있다는 말이다. 크라우드 펀드를 하는 동안 무슨 일이 일어났을 때, 벌어진 상황을 파악하기 위하여 프로세스를 중지할 수 있게 된다.

첫번째 단계는 토큰 컨트랙트를 만드는 일이다.

`touch contracts/GustavoCoin.sol`

코드는 아래와 같다.

```
pragma solidity ^0.4.13;

import 'zeppelin-solidity/contracts/token/MintableToken.sol';

contract GustavoCoin is MintableToken {
  string public name = "GUSTAVO COIN";
  string public symbol = "GUS";
  uint256 public decimals = 18;
}
```

얼마나 간단한가?!

이것이 바로 토큰 컨트랙트이다. 사실 OpenZeppelin 스마트 컨트랙트 템플릿은 무거운 책임을 모두 부담하고 있다. 여기서 `MintableToken`을 참조하고 있다. 토큰을 내고 배정할 수 있는 소유자가 공급을 제어할 때 토큰을 소유하게 된다는 아이디어이다.??? 이 컨트랙트가 무엇을 하는 지 좀더 들여다보려면, 다음을 확인하면 된다. `node_modules/zeppelin-solidity/contracts/token/MintableToken.sol`

다음 단계는 `Crowdsale` 컨트랙트 생성이다.

`touch contracts/GustavoCoinCrowdsale.sol`

기본적으로 `node_modules/zeppelin-solidity/contracts/crowdsale/Crowdsale.sol`에서 컨트랙트를 상속받는다. 단지 아래 코드로 끝이다.

아름답지 않은가? OpenZeppelin이 장점으로 제공하는 안전한 컨트랙트를 사용하고 있는 것이다. `GustavoCoinCrowdsale` 은 `Crowdsale` 에서 상속되었다는 것을 주의해야 한다. `GustavoCoinCrowdsale`을 베포하려면, `Crowdsalecontract`마다 `startTime`, `endTime`, `timestamps`, 이더 량에 따른 토큰 량, 컨트랙트 소유자의 지갑 주소 등과 같은 파라미터를 생성자에 전달해야 한다.

이 컨트랙트를 베포해 보자. 새 터미널 탭을 열고 다음을 실행한다.

`$ testrpc -u 0`

이것은 잠기지 않은 하나의 계정을 가진 `testrpc`를 실행하는데, 우리는 `testrpc`를 개발 목적으로 사용하려고 한다.

`migrations/2_deploy_contracts.js` 파일을 열고 아래와 같이 수정한다.

```
const GustavoCoinCrowdsale = artifacts.require("./GustavoCoinCrowdsale.sol")

module.exports = function(deployer, network, accounts) {
  const startTime = web3.eth.getBlock(web3.eth.blockNumber).timestamp + 1 // one second in the future
  const endTime = startTime + (86400 * 20) // 20 days
  const rate = new web3.BigNumber(1000)
  const wallet = accounts[0]

  deployer.deploy(GustavoCoinCrowdsale, startTime, endTime, rate, wallet)
};
```

여기서 `GustavoCoin`을 배포하지 않는다. `GustavoCoinCrowdsale`을 배포하면 생성되기 때문이다. Truffle을 설치했던 터미널에 다음 명령을 실행한다.

```
$ truffle compile
$ truffle migrate
```

testrpc가 실행 중인 터미널을 보면, 컨트랙트가 성공적으로 배포된 것을 볼 수 있을 것이다.

좋다, GUS 토큰을 좀 사보자.

`$ truffle console` 실행한다.

이 명령은 truffle 콘솔을 열고 web3.js API를 사용하여 배포된 컨트랙트와 상호작용할 것이다.

```
// The account that will buy GUS tokens.
// GUS 토큰을 살 계정
> account1 = web3.eth.accounts[1]
'0xddac5d057c79facd674bc95dfd9104076fd34d6b'

// The address of the GUS token instance that was created when the crowdsale contract was deployed
// assign the result of GustavoCoinCrowdsale.deployed() to the variable crowdsale
// crowdsale 컨트랙트가 배포될 때 생성된 GUS 토큰 인스턴스의 주소는
// GustavoCoinCrowdsale.deployed()의 결과를 변수 crowdsale에 지정된다.
> GustavoCoinCrowdsale.deployed().then(inst => { crowdsale = inst })
> undefined
> crowdsale.token().then(addr => { tokenAddress = addr } )
> tokenAddress
'0x87a784686ef69304ac0cb1fcb845e03c82f4ce16'
> gustavoCoinInstance = GustavoCoin.at(tokenAddress)

// 이제 account1이 가지고 있는 GUS 토큰의 갯수를 확인한다. 0이어야 한다.
gustavoCoinInstance.balanceOf(account1).then(balance => balance.toString(10))
'0'

// Buying GUS tokens
// GUS 토큰을 산다.
> GustavoCoinCrowdsale.deployed().then(inst => inst.sendTransaction({ from: account1, value: web3.toWei(5, "ether")}))
{ tx: '0x68aa48e1f0d0248835378caa1e5b2051be35a5ff1ded82878683e6072c0a0cfc',
  receipt:
   { transactionHash: '0x68aa48e1f0d0248835378caa1e5b2051be35a5ff1ded82878683e6072c0a0cfc',
     transactionIndex: 0,
     blockHash: '0xb48ceed99cf6ddd4f081a99474113c4c16ecf61f76625a6559f1686698ee7d57',
     blockNumber: 5,
     gasUsed: 68738,
     cumulativeGasUsed: 68738,
     contractAddress: null,
     logs: [] },
  logs: [] }
undefined

// Check the amount of GUS tokens for account1 again. It should have some now.
// 다시 account1이 가지고 있는 GUS 토큰의 갯수를 확인한다. 0이 아니어야 한다.
> gustavoCoinInstance.balanceOf(account1).then(balance => account1GusTokenBalance = balance.toString(10))
'5000000000000000000000'

// When we created our token we made it with 18 decimals, which the same as what ether has. That's a lot of zeros, let's display without the decimals:
// 토큰이 생성될 때, ether의 자리수와 동일하게, 십진수 18자리로 생성되었는데, 0이 너무 많다. 0를 제외하고 표시해 보자.
> web3.fromWei(account1GusTokenBalance, "ether")
'5000'
```

예! 잘 동작한다.

이 다음 어디로 가면 좋을까?

다음은 Ethereum 테스트넷에서 이 코드를 테스트해 볼 수도 있고, CrowdsaleToken 컨트랙트와 연동된 웹앱을 만들어 볼 수도 있다.(이 코드는 Truffle 파일들이 포함된 앱 폴더 내에서 유효하다는 것을 주의해야 한다.) 컨트랙트에 마감날짜, 토큰 제한값 등의 기능을 추가해보는 것도 좋겠다. 당신 내면의 토큰 창조자를 깨워보라.

이더리움 커뮤니티는 매일 성장하고 있지만, 개발자들 경험치를 올리는 훌륭한 일을 하는 도구 중의 하나인 Truffle 이나 OpenZeppelin 같은 도구들이 많이 나오는 것은 아직 아니다.

지금부터 당신이 무엇을 코딩할 것이지 궁금하다.

어쨌든, 이 글의 코드를 포함하고 있는 [repo는 여기를 참조](https://github.com/gustavoguimaraes/my-ico)하면 된다.

이 글에 사용된 코드를 검토해준 Francisco Giordano에게 감사의 말을 전한다.