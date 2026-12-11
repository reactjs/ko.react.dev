---
title: "React Server Components의 서비스 거부(DoS) 및 소스 코드 노출 취약점"
author: React 팀
date: 2025/12/11
description: 보안 연구원들이 지난주의 심각한 취약점 패치를 분석하던 중 React Server Components에서 두 가지 추가 취약점을 발견하여 공개했습니다. 높음 심각도의 서비스 거부(CVE-2025-55184)와 중간 심각도의 소스 코드 노출(CVE-2025-55183) 취약점입니다.


---

2025년 12월 11일, [React 팀](/community/team)

_2026년 1월 26일 업데이트됨._

---

<Intro>

보안 연구원들이 지난주의 심각한 취약점 패치를 분석하던 중 React Server Components에서 두 가지 추가 취약점을 발견하여 공개했습니다.

**이번 새로운 취약점들은 원격 코드 실행을 허용하지 않습니다.** React2Shell 패치는 원격 코드 실행 악용을 완화하는 데 여전히 유효합니다.

</Intro>

---

새롭게 공개된 취약점은 다음과 같습니다.

- **서비스 거부 - 높음 심각도**: [CVE-2025-55184](https://www.cve.org/CVERecord?id=CVE-2025-55184), [CVE-2025-67779](https://www.cve.org/CVERecord?id=CVE-2025-67779), [CVE-2026-23864](https://www.cve.org/CVERecord?id=CVE-2026-23864) (CVSS 7.5)
- **소스 코드 노출 - 중간 심각도**: [CVE-2025-55183](https://www.cve.org/CVERecord?id=CVE-2025-55183) (CVSS 5.3)

새로 공개된 취약점의 심각도를 고려해 즉시 업그레이드하는 것을 권장합니다.

<Note>

#### 앞서 공개된 패치에도 취약점이 남아 있습니다. {/*the-patches-published-earlier-are-vulnerable*/}

이전 취약점에 대응해 이미 업데이트했더라도 다시 업데이트해야 합니다.

19.0.3, 19.1.4, 19.2.3 버전으로 업데이트했다면 [해당 패치는 불완전하므로](#additional-fix-published) 다시 업데이트해야 합니다.

업그레이드 단계는 [이전 글의 안내](/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#update-instructions)를 참고하세요.

-----

_2026년 1월 26일 업데이트됨._

</Note>

이 취약점들에 대한 자세한 내용은 수정 사항 배포가 완료된 후 공개될 예정입니다.

## 즉각적인 조치 필요 {/*immediate-action-required*/}

이 취약점들은 [CVE-2025-55182](/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)와 동일한 패키지 및 버전에서 발생합니다.

대상에는 다음 패키지의 19.0.0, 19.0.1, 19.0.2, 19.0.3, 19.1.0, 19.1.1, 19.1.2, 19.1.3, 19.2.0, 19.2.1, 19.2.2, 19.2.3 버전이 포함됩니다.

* [react-server-dom-webpack](https://www.npmjs.com/package/react-server-dom-webpack)
* [react-server-dom-parcel](https://www.npmjs.com/package/react-server-dom-parcel)
* [react-server-dom-turbopack](https://www.npmjs.com/package/react-server-dom-turbopack?activeTab=readme)

수정 사항은 19.0.4, 19.1.5, 19.2.4 버전에 백포트되었습니다. 위 패키지 중 하나라도 사용하고 있다면 즉시 수정된 버전으로 업그레이드하세요.

이전과 마찬가지로, 앱의 React 코드가 서버를 사용하지 않는다면 이 취약점의 영향을 받지 않습니다. 앱이 React Server Components를 지원하는 프레임워크, 번들러, 번들러 플러그인을 사용하지 않는다면 이 취약점의 영향을 받지 않습니다.

<Note>

#### 심각한 CVE가 후속 취약점 발견으로 이어지는 일은 흔합니다. {/*its-common-for-critical-cves-to-uncover-followup-vulnerabilities*/}

심각한 취약점이 공개되면 보안 연구원들은 초기 완화 조치를 우회할 수 있는지 시험하기 위해 인접 코드 경로를 집중적으로 점검하며 변종 공격 기법을 찾습니다.

이러한 양상은 JavaScript뿐만 아니라 업계 전반에서 나타납니다. 예를 들어 [Log4Shell](https://nvd.nist.gov/vuln/detail/cve-2021-44228) 이후에도 커뮤니티가 기존 수정 사항을 검증하는 과정에서 추가 CVE([1](https://nvd.nist.gov/vuln/detail/cve-2021-45046), [2](https://nvd.nist.gov/vuln/detail/cve-2021-45105))가 보고되었습니다.

추가 공개가 부담스러울 수는 있지만, 이는 대체로 건강한 대응 주기가 작동하고 있다는 신호입니다.

</Note>

### 영향을 받는 프레임워크와 번들러 {/*affected-frameworks-and-bundlers*/}

일부 React 프레임워크와 번들러는 취약한 React 패키지에 의존하거나, 피어 의존성으로 두거나, 패키지 자체에 포함하고 있었습니다. 영향을 받는 React 프레임워크와 번들러는 다음과 같습니다. [next](https://www.npmjs.com/package/next), [react-router](https://www.npmjs.com/package/react-router), [waku](https://www.npmjs.com/package/waku), [@parcel/rsc](https://www.npmjs.com/package/@parcel/rsc), [@vitejs/plugin-rsc](https://www.npmjs.com/package/@vitejs/plugin-rsc), [rwsdk](https://www.npmjs.com/package/rwsdk).

업그레이드 단계는 [이전 글의 안내](/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#update-instructions)를 참고하세요.

### 호스팅 제공업체의 완화 조치 {/*hosting-provider-mitigations*/}

이전과 마찬가지로 여러 호스팅 제공업체와 협력해 임시 완화 조치를 적용했습니다.

앱 보안을 이 조치에만 의존해서는 안 되며, 여전히 즉시 업데이트해야 합니다.

### React Native {/*react-native*/}

모노레포나 `react-dom`을 사용하지 않는 React Native 사용자의 경우 `package.json`에 `react` 버전이 고정되어 있을 것이므로 별도의 추가 조치가 필요하지 않습니다.

모노레포 환경에서 React Native를 사용하고 있다면 영향받는 패키지가 설치되어 있는 경우 해당 패키지_만_ 업데이트해야 합니다.

- `react-server-dom-webpack`
- `react-server-dom-parcel`
- `react-server-dom-turbopack`

이는 보안 권고 사항을 완화하기 위해 필요하지만 `react`와 `react-dom`까지 업데이트할 필요는 없으므로 React Native에서 버전 불일치 오류가 발생하지 않습니다.

자세한 내용은 [이 이슈](https://github.com/react/react-native/issues/54772#issuecomment-3617929832)를 참고하세요.

---

## 높음 심각도: 다중 서비스 거부 {/*high-severity-multiple-denial-of-service*/}

**CVE:** [CVE-2026-23864](https://www.cve.org/CVERecord?id=CVE-2026-23864)
**기본 점수:** 7.5 (높음)
**날짜:** 2026년 1월 26일

보안 연구원들은 React Server Components에 추가적인 서비스 거부(DoS) 취약점이 여전히 존재한다는 사실을 발견했습니다.

이 취약점들은 서버 함수 엔드포인트에 특수하게 조작된 HTTP 요청을 전송할 때 트리거되며, 실행되는 취약한 코드 경로와 애플리케이션 설정 및 애플리케이션 코드에 따라 서버 충돌, 메모리 부족(OOM) 예외, 또는 과도한 CPU 사용량을 유발할 수 있습니다.

1월 26일에 배포된 패치는 이러한 서비스 거부 취약점을 완화합니다.

<Note>

#### 추가 수정 사항 배포됨 {/*additional-fix-published*/}

[CVE-2025-55184](https://www.cve.org/CVERecord?id=CVE-2025-55184)의 서비스 거부 취약점을 해결하려던 초기 수정 사항은 불완전했습니다.

그로 인해 이전 버전들도 취약한 상태로 남아 있었습니다. 19.0.4, 19.1.5, 19.2.4 버전은 안전합니다.

-----

_2026년 1월 26일 업데이트됨._

</Note>

---

## 높음 심각도: 서비스 거부 {/*high-severity-denial-of-service*/}

**CVE:** [CVE-2025-55184](https://www.cve.org/CVERecord?id=CVE-2025-55184) 및 [CVE-2025-67779](https://www.cve.org/CVERecord?id=CVE-2025-67779)
**기본 점수:** 7.5 (높음)

보안 연구원들은 임의의 서버 함수 엔드포인트로 악의적인 HTTP 요청을 만들어 전송하면 React가 이를 역직렬화하는 과정에서 무한 루프에 빠져 서버 프로세스가 멈추고 CPU를 소모하게 만들 수 있음을 발견했습니다. 앱에서 React 서버 함수 엔드포인트를 구현하지 않았더라도 React Server Components를 지원한다면 여전히 취약할 수 있습니다.

이로 인해 공격자가 사용자의 제품 접근을 차단하거나 서버 환경의 성능에 영향을 줄 수 있는 취약점 경로가 만들어집니다.

오늘 배포된 패치는 무한 루프를 방지해 이 문제를 완화합니다.

## 중간 심각도: 소스 코드 노출 {/*low-severity-source-code-exposure*/}

**CVE:** [CVE-2025-55183](https://www.cve.org/CVERecord?id=CVE-2025-55183)
**기본 점수:** 5.3 (중간)

한 보안 연구원은 취약한 서버 함수에 악의적인 HTTP 요청을 보내면 모든 서버 함수의 소스 코드가 안전하지 않게 반환될 수 있음을 발견했습니다. 이를 악용하려면 문자열로 변환된 인수를 명시적 또는 암묵적으로 노출하는 서버 함수가 존재해야 합니다.

```javascript
'use server';

export async function serverFunction(name) {
  const conn = db.createConnection('SECRET KEY');
  const user = await conn.createUser(name); // 암묵적으로 문자열화되어 db에 유출됨

  return {
   id: user.id,
   message: `Hello, ${name}!` // 명시적으로 문자열화되어 응답에 유출됨
  }}
```

공격자는 다음과 같은 내용을 유출할 수 있습니다.

```txt
0:{"a":"$@1","f":"","b":"Wy43RxUKdxmr5iuBzJ1pN"}
1:{"id":"tva1sfodwq","message":"Hello, async function(a){console.log(\"serverFunction\");let b=i.createConnection(\"SECRET KEY\");return{id:(await b.createUser(a)).id,message:`Hello, ${a}!`}}!"}
```

오늘 배포된 패치는 서버 함수 소스 코드가 문자열로 변환되는 것을 방지합니다.

<Note>

#### 소스 코드에 포함된 비밀 값만 노출될 수 있습니다. {/*only-secrets-in-source-code-may-be-exposed*/}

소스 코드에 하드코딩된 비밀 값은 노출될 수 있지만, `process.env.SECRET`과 같은 런타임 비밀 값은 영향을 받지 않습니다.

노출되는 코드의 범위는 서버 함수 내부 코드로 제한되지만, 번들러가 인라인 처리를 얼마나 수행하느냐에 따라 다른 함수가 포함될 수도 있습니다.

항상 프로덕션 번들을 기준으로 검증하세요.

</Note>

---

## 타임라인 {/*timeline*/}
* **12월 3일**: [Andrew MacPherson](https://github.com/AndrewMohawk)이 Vercel과 [Meta 버그 바운티](https://bugbounty.meta.com/)에 소스 코드 노출 취약점을 제보함.
* **12월 4일**: [RyotaK](https://ryotak.net)이 [Meta 버그 바운티](https://bugbounty.meta.com/)에 초기 서비스 거부 취약점을 제보함.
* **12월 6일**: React 팀이 두 문제를 모두 확인하고 조사를 시작함.
* **12월 7일**: 초기 수정 사항을 작성하고 React 팀이 새로운 패치를 검증 및 계획하기 시작함.
* **12월 8일**: 영향을 받는 호스팅 제공업체와 오픈소스 프로젝트에 알림.
* **12월 10일**: 호스팅 제공업체의 완화 조치가 적용되고 패치 검증이 완료됨.
* **12월 11일**: Shinsaku Nomura가 [Meta 버그 바운티](https://bugbounty.meta.com/)에 추가 서비스 거부 취약점을 제보함.
* **12월 11일**: 패치가 배포되고 [CVE-2025-55183](https://www.cve.org/CVERecord?id=CVE-2025-55183) 및 [CVE-2025-55184](https://www.cve.org/CVERecord?id=CVE-2025-55184)로 공개됨.
* **12월 11일**: 내부적으로 누락된 서비스 거부 사례를 추가로 발견해 패치하고 [CVE-2025-67779](https://www.cve.org/CVERecord?id=CVE-2025-67779)로 공개됨.
* **1월 26일**: 추가 서비스 거부 사례가 발견되어 패치하고 [CVE-2026-23864](https://www.cve.org/CVERecord?id=CVE-2026-23864)로 공개됨.
---

## 감사 인사 {/*attribution*/}

소스 코드 노출 취약점을 제보한 [Andrew MacPherson(AndrewMohawk)](https://github.com/AndrewMohawk)과 서비스 거부 취약점을 제보한 GMO Flatt Security Inc의 [RyotaK](https://ryotak.net), Bitforest Co., Ltd.의 Shinsaku Nomura에게 감사드립니다. 추가 서비스 거부 취약점을 제보한 [Winfunc Research](https://winfunc.com)의 [Mufeed VH](https://x.com/mufeedvh), [Joachim Viide](https://jviide.iki.fi), [GMO Flatt Security Inc](https://flatt.tech/en/)의 [RyotaK](https://ryotak.net), Tencent Security YUNDING LAB의 Xiangwei Zhang에게도 감사드립니다.
