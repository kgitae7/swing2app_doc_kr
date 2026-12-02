---
description: 스윙투앱 WebView 모듈(푸시전용)에 인앱결제 모듈을 Javascript API 로 구현하기
---

# iOS 인앱결제 구현하기

스윙투앱에서 제공하는 푸시전용 프로토타입의 앱을 제어할 수 있는 javascript API 입니다.

* 인앱 모듈은 프리미엄 사용자 또는 별도의 커스터마이징 및 플러그인 구매자에 한해서 이용이 가능합니다.
* 기본형과 무제한 이용권 사용자는 인앱을 이용할 수 없습니다.

공통적으로 아래의 js 파일을 include 하여 사용하시고 아래의 API 명세를 통해서

필요한 기능을 실행하시면 됩니다.

{% hint style="info" %}
공통 js 파일 HTML 파일에 아래의 js 파일을 포함시켜주세요
{% endhint %}

{% code overflow="wrap" %}
```html
<script src="https://pcdn2.swing2app.co.kr/swing_public_src/v3/2026_12_01_001/js/swing_app_on_web.js"></script>
```
{% endcode %}

{% hint style="success" %}
**2026-12-01 업데이트 내용 (비구독 상품 결제 안정화)**

* **결제 결과 전달 보장**: 이 업데이트가 반영되어 새로 빌드·배포된 앱은 결제 결과(`responseCode == 1`)가 웹에 실제로 전달된 뒤에만 App Store 거래를 완료 처리합니다. 결제 중 페이지가 다시 로드되는 등으로 결과가 전달되지 못하면 거래를 보관합니다. **기존 웹 코드는 수정하지 않아도 그대로 동작합니다.**
* **미처리 구매 복구**: 보관된 결제를 다시 받아 지급할 수 있습니다. 안드로이드와 같은 API 입니다. ([바로가기](ios-inapp-javascript.md#recover-purchases))
* **결제 대기 알림**: 결제가 아직 완료되지 않은 경우(자녀 구매 요청 승인 대기 등) 응답 코드 `-100` 으로 알려줍니다.
* **회원 식별값 전달**: 결제 시 회원 식별값을 함께 보낼 수 있습니다. ([바로가기](ios-inapp-javascript.md#account-token))

미처리 구매 복구와 회원 식별값은 **js lib `2026_12_01_001` 이상**과 **이 업데이트가 반영되어 새로 빌드·배포된 앱**에서 사용할 수 있습니다. 이전 버전 앱에서는 신규 기능이 무시되며, 기존 결제 동작은 그대로 유지됩니다. ([버전별 동작](ios-inapp-javascript.md#version-matrix))
{% endhint %}

## iOS 인앱결제 구현 <a href="#ios-inapp" id="ios-inapp"></a>

### 결제 결과 콜백 공통 규칙 <a href="#callback-rule" id="callback-rule"></a>

`buy`, `subscribe`, `autoSubscribe` 는 결제가 끝나면 콜백 `function(responseCode, data)` 를 호출합니다.

* `responseCode` 는 **문자열**입니다. `==` 로 비교하거나 `String(responseCode)` 로 변환해서 비교하세요.
* 결제 성공 시 `data` 는 JSON 문자열입니다. `JSON.parse(data)` 로 변환해서 사용하세요.
* 같은 결제가 여러 번 전달될 수 있으므로, 서버는 `transactionIdentifier` 기준으로 **한 번만 지급**해야 합니다.

#### 결제 결과 코드

| 코드     | 의미                                | 처리                                                                                                                                                               |
| ------ | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `1`    | 결제 완료                             | `receipt` 또는 `transaction.transactionIdentifier` 로 서버에서 검증한 뒤 상품을 지급합니다.                                                                                         |
| `-100` | **결제 대기**                         | 결제가 아직 완료되지 않았거나(자녀 구매 요청 승인 대기 등) 영수증을 확인할 수 없는 상태입니다. **상품을 지급하지 마세요.** 결제가 완료되면 `1` 로 다시 전달되거나 [미처리 구매 복구](ios-inapp-javascript.md#recover-purchases)로 전달됩니다. |
| `2`    | 사용자 취소                            | 안내 후 종료합니다.                                                                                                                                                      |
| `0`    | 알 수 없는 오류, 상품 정보 조회 실패, 잘못된 상품 ID | 두 번째 인자의 메시지를 확인하세요. 상품 ID 와 App Store Connect 등록 상태를 점검합니다.                                                                                                     |
| `101`  | 결제를 진행할 수 없는 클라이언트                | 기기·계정 설정을 확인하도록 안내합니다.                                                                                                                                           |
| `3`    | 잘못된 결제 요청                         | 상품 ID 를 확인하세요.                                                                                                                                                   |
| `4`    | 이 기기에서 결제가 허용되지 않음 (스크린 타임 제한 등)  | 안내 후 종료합니다.                                                                                                                                                      |
| `5`    | 현재 국가 스토어에서 판매하지 않는 상품            | 상품 판매 국가 설정을 확인하세요.                                                                                                                                              |
| `6`    | 클라우드 서비스 접근 권한 없음                 | 안내 후 종료합니다.                                                                                                                                                      |
| `7`    | 네트워크 연결 실패                        | 다시 시도하도록 안내합니다.                                                                                                                                                  |
| `8`    | 클라우드 서비스 권한이 취소됨                  | 안내 후 종료합니다.                                                                                                                                                      |

{% hint style="warning" %}
결제 대기(`-100`) 상태에서는 상품을 지급하지 않습니다. 결제가 실제로 완료되어 `1` 이 전달된 뒤에만 지급하세요.
{% endhint %}

### 결제방식별 인앱 결제 구현하기

### (1) 비구독 상품 인앱 결제 구현 예제 <a href="#none-sub-product" id="none-sub-product"></a>

비구독 상품은 소모성과 비소모성 상품으로 구분됩니다. 소모성 상품과 비구독상품은 앱스토어 코넥트에서 상품을 등록할때 설정을 통해서 등록이 가능합니다.

#### 앱스토어의 소모성 상품

앱스토어에서 소모성 상품은 사용자가 구매한 후 일정량 소모되거나 사라지는 디지털 콘텐츠입니다. 이러한 상품은 구매 후 즉시 사용 가능하며, 사용자가 재구매할 수 있습니다.

(예: 게임 아이템, 충전 포인트 등)

#### 앱스토어의 비소모성 상품

비소모성 상품은 한 번 구매하면 영구적으로 사용 가능한 상품을 말합니다. 예를 들어, 광고 제거 기능이나 특정 기능의 영구적인 해제 등이 해당됩니다. 비소모성 상품은 반복 구매가 불가능하여, 구매 완료 상태를 사용자 계정에 저장하고 관리해야 합니다.

(예: 유료 컨텐츠 구매, 영화 다운로드 등)

#### 구현 예제

구현을 시작하기 전에, 앱스토어 콘솔에서 소모성 상품 또는 비소모성 상품을 생성하고, 해당 상품 ID를 준비합니다. 아래는 비구독상품 결제를 스윙투앱 모듈에서 구현하는 코드의 예시입니다:

```javascript
var productId = 'test_product_id';
swingWebViewPlugin.app.inapp.buy(productId,
    function(responseCode,data) {
        console.log('responseCode : ' + responseCode + ', ret : ' + JSON.stringify(data));
        if( responseCode == 1 ) // 성공
        {
            console.log('originalData : ' + data );
            // 값 예시
            // responseCode : 1, ret : "{\"transaction\":{\"transactionIdentifier\":\"2000000524327453\",\"transactionDate\":1764567890000},\"productId\":\"coin_100\",\"needsFinishTransaction\":false,\"originalTransaction\":{\"transactionIdentifier\":null},\"receipt\":\"=test=\",\"quantity\":1,\"purchaseToken\":\"2000000524327453\",\"orderId\":\"2000000524327453\",\"transactionId\":\"2000000524327453\",\"purchaseTime\":1764567890000,\"swingProductType\":\"consume\",\"platform\":\"ios\"}"
            data = JSON.parse(data);
            var receipt = data.receipt;
            var productId = data.productId;
            var transactionIdentifier = data.transaction.transactionIdentifier;

            // ajax 호출을 통해 서버에 transaction 정보를 확인한 뒤 상품을 지급하세요.
            // 서버는 transactionIdentifier 기준으로 한 번만 지급해야 합니다.
            // 거래 정보 확인 backend 구현은 아래의 API 를 참고하시면 됩니다.
            // https://developer.apple.com/documentation/appstoreserverapi/get-transaction-info
            console.log('receipt : ' + receipt );
            console.log('transactionId : ' + transactionIdentifier );
            console.log('productId : ' + productId );

        }
        else if( responseCode == -100 ) // 결제 대기: 지급하지 않음
        {
            console.log('결제 대기 중입니다.');
        }
        else    // 기타 에러
        {
            console.log('error code : ' + responseCode );
        }

    })
```

이 코드는 사용자가 제품을 구매하려고 할 때 결제 API를 호출하고, 결제 성공 시 영수증을 처리하는 과정을 보여줍니다. 각 단계에서 발생할 수 있는 오류를 처리하여 사용자 경험을 향상시키는 것이 중요합니다.

{% hint style="info" %}
* 결제 결과가 웹에 전달된 경우에만 앱이 App Store 거래를 완료 처리합니다. 결제 중 페이지가 다시 로드되어 콜백이 사라졌다면 거래는 보관되며, [미처리 구매 복구](ios-inapp-javascript.md#recover-purchases)로 다시 받을 수 있습니다.
* 기존 필드(`receipt`, `productId`, `transaction.transactionIdentifier`)는 이전과 같습니다. `purchaseToken`, `orderId`, `transactionId` 는 모두 `transaction.transactionIdentifier` 와 같은 값이며, 안드로이드와 같은 코드로 처리할 수 있도록 추가되었습니다.
{% endhint %}

### 회원 식별값 전달 <a href="#account-token" id="account-token"></a>

결제 시 서비스의 회원 식별값을 App Store 결제에 함께 기록할 수 있습니다. 서버가 App Store Server Notifications 나 App Store Server API 로 결제를 조회할 때, 어떤 회원의 결제인지 매칭하는 데 사용합니다.

`buy` 의 **마지막 선택 인자 `options`** 로 전달합니다. 생략하면 기존과 동일하게 동작합니다.

```javascript
// 회원 식별값: 서버에서 회원별로 발급한 UUID 를 사용하세요.
var options = { obfuscatedAccountId: '9b2f6c1e-3d4a-4f8b-a1c2-7e5d9f0b1234' };

swingWebViewPlugin.app.inapp.buy(productId, callback, options);
```

{% hint style="danger" %}
* 이메일, 전화번호, 이름 등 **개인정보를 그대로 넣지 마세요.**
* **UUID 형식**으로 넣어야 App Store Server API 응답의 `appAccountToken` 으로 확인할 수 있습니다.
* 안드로이드와 같은 인자를 사용하므로, 한 코드로 두 플랫폼을 처리할 수 있습니다.
{% endhint %}

```javascript
if (swingWebViewPlugin.app.inapp.isAccountIdSupported()) {
    // 회원 식별값 전달 가능 (신규 앱)
} else {
    // 이전 버전 앱: 회원 식별값은 무시되고 결제는 정상 진행됩니다.
}
```

* 이전 버전 앱에서는 회원 식별값이 전달되지 않습니다. 서버는 식별값이 없는 결제도 처리할 수 있어야 합니다.
* 현재 iOS 는 `buy` 에서만 회원 식별값을 전달합니다.

### (2) 구독 상품 인앱 결제 구현 예제 <a href="#sub-product" id="sub-product"></a>

구독상품은 앱스토어 코넥트에서 상품을 등록할때 설정을 통해서 등록이 가능합니다.

정기 구독 및 비정기 구독 상품 모두 아래의 코드로 결제를 진행할 수 있습니다.

### 앱스토어 인앱 결제 구독 상품 설명

앱스토어의 인앱 결제 구독은 사용자가 특정 기간 동안 지속적으로 서비스를 사용할 수 있도록 하는 결제 모델입니다. 구독 상품은 주로 정기적인 콘텐츠 업데이트가 있는 앱에서 활용됩니다. 구독 모델은 고객 유지율을 높이고, 안정적인 수익 창출을 도와줍니다.

#### 구독 상품 예제 코드

구독 상품 결제를 처리할 때 아래와 같은 예제를 참고할 수 있습니다:

```javascript
var productId = 'test_product_id';
swingWebViewPlugin.app.inapp.subscribe(productId,
    function(responseCode,data) {
        console.log('responseCode : ' + responseCode + ', ret : ' + JSON.stringify(data));
        if( responseCode == 1 ) // 성공
        {
            console.log('originalData : ' + data );
            data = JSON.parse(data);

            // 구독 결제는 성공 시 콜백이 한 번 더 호출될 수 있습니다.
            // 두 번째 호출의 data 는 영수증 항목 배열이므로 구분해서 처리합니다.
            if( Array.isArray(data) )
            {
                return;
            }

            // 값 예시
            // responseCode : 1, ret : "{\"transaction\":{\"transactionIdentifier\":\"2000000524327453\"},\"productId\":\"swbwregsubweek\",\"needsFinishTransaction\":false,\"originalTransaction\":{\"transactionIdentifier\":null},\"receipt\":\"=test=\",\"quantity\":1}"
            var receipt = data.receipt;
            var productId = data.productId;
            var transactionIdentifier = data.transaction.transactionIdentifier;

            console.log('receipt : ' + receipt );
            console.log('transactionId : ' + transactionIdentifier );
            console.log('productId : ' + productId );

            // ajax 호출을 통해 서버에 transaction 정보를 확인해보세요.
            // 유효한 구독 상품인지 확인을 위해 아래의 함수를 호출합니다.
            // 구독 상태 정보 backend 구현은 아래의 API 를 참고하시면 됩니다.
            // https://developer.apple.com/documentation/appstoreserverapi/get_all_subscription_statuses
        }
        else    // 기타 에러
        {
            var errorCode = responseCode;
            var errorMsg = data;
            console.log('error code : ' + errorCode + ', msg : ' + errorMsg );
            // 에러 코드는 위의 "결제 결과 코드" 표를 참고하세요.
        }

    })
```

위의 코드에서는 사용자가 구독을 구매하려고 할 때 결제 API를 호출하고, 결제가 성공적으로 완료되면 관련 데이터를 처리합니다. 구독 상태를 지속적으로 확인하고 갱신하여 사용자가 콘텐츠를 지장 없이 사용할 수 있도록 보장합니다.

{% hint style="info" %}
구독 상품은 [미처리 구매 복구](ios-inapp-javascript.md#recover-purchases) 대상이 아닙니다. 구독 상태는 App Store Server API 로 서버에서 확인하세요.
{% endhint %}

## 앱스토어 구독 여부 체크 <a href="#check-subscribe" id="check-subscribe"></a>

특정 `productId`(구독 상품)에 대해 사용자의 **현재 구독 활성 상태**를 네이티브에서 확인하여 웹(JS)로 반환

<mark style="color:red;">\*\* js lib 2025\_08\_29\_001 부터 사용가능</mark>

```javascript
swingWebViewPlugin.app.inapp.isSubscribed(productId, function(value) {
  if (value) {
    // 구독중
  } else {
    // 미구독 상태
  }
});
```

## 결제 결과를 받지 못했을 때: 미처리 구매 복구 <a href="#recover-purchases" id="recover-purchases"></a>

<mark style="color:red;">\*\* js lib 2026\_12\_01\_001 이상 + 이 업데이트가 반영되어 새로 빌드·배포된 앱에서 사용가능</mark>

결제 도중 앱이 백그라운드로 가거나 페이지가 다시 로드되면, `buy` 에 넘긴 콜백이 사라질 수 있습니다. 이 경우 결제는 완료되었지만 웹은 결과를 받지 못합니다.

앱은 이런 결제를 **완료 처리하지 않은 채** 보관합니다. 보관된 결제는 앱을 종료했다가 다시 실행해도 사라지지 않습니다. 웹이 아래 API 로 다시 받아 서비스에 반영한 뒤 확인을 알려주면, 그때 앱이 결제를 완료 처리합니다.

#### 처리 흐름

1. 페이지가 로드될 때마다 `getPendingPurchases` 를 호출해 보관된 결제를 받습니다.
2. 각 결제를 서버에서 검증하고 상품을 지급합니다. (결제 성공 콜백에서 쓰던 처리를 그대로 사용하면 됩니다.)
3. 서버 반영이 끝나면 `confirmPendingPurchase(purchase.purchaseToken)` 를 호출합니다. 앱이 결제를 완료 처리하고 보관 목록에서 지웁니다.

#### API

| 함수                                                | 설명                                                                                                                       |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `getPendingPurchases(callback)`                   | 웹으로 전달되지 못한 결제 목록을 받습니다. `callback(purchasesJson)` 의 인자는 JSON 배열 문자열이며, 없으면 `'[]'` 입니다. 각 항목은 `buy` 결제 성공 데이터와 같은 형식입니다. |
| `confirmPendingPurchase(purchaseToken, callback)` | 서버 반영을 마친 결제를 확인합니다. `callback(responseCode, purchaseToken)` 의 `responseCode` 는 항상 `'0'` 입니다. (이미 완료 처리된 결제도 `'0'`)      |
| `setRecoveredPurchaseListener(callback)`          | 페이지가 열려 있는 동안 앱이 미처리 결제를 새로 찾으면 `callback(purchasesJson)` 으로 알려줍니다. (예: 결제 대기였던 결제가 승인된 경우, 결제 콜백이 사라진 경우)               |
| `isPendingPurchasesSupported()`                   | 앱이 미처리 구매 복구를 지원하는지 확인합니다.                                                                                               |

#### 예제 코드

```javascript
var inapp = swingWebViewPlugin.app.inapp;

// 결제 성공 콜백에서 쓰던 서버 처리를 함수로 만들어 함께 사용합니다.
function grantPurchase(purchase, onGranted) {
    fetch('https://your-server.com/api/ios/verify-purchase', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            productId: purchase.productId,
            transactionId: purchase.transaction.transactionIdentifier,
            receipt: purchase.receipt
        })
    })
    .then(function (res) { return res.json(); })
    .then(function (result) {
        if (result.success && onGranted) {
            onGranted();
        }
    });
}

function grantPendingPurchases(purchasesJson) {
    JSON.parse(purchasesJson).forEach(function (purchase) {
        grantPurchase(purchase, function () {
            // 서버 반영이 끝난 뒤에만 확인합니다.
            inapp.confirmPendingPurchase(purchase.purchaseToken, function (code, token) {
                console.log('confirm ' + token + ' -> ' + code);
            });
        });
    });
}

// 1) 페이지가 로드될 때마다 미처리 결제를 조회합니다.
window.addEventListener('load', function () {
    inapp.getPendingPurchases(grantPendingPurchases);
});

// 2) 페이지가 열려 있는 동안 새로 찾은 미처리 결제도 받습니다.
inapp.setRecoveredPurchaseListener(grantPendingPurchases);
```

{% hint style="warning" %}
* 같은 결제가 여러 번 전달될 수 있으므로, 서버는 `transactionIdentifier` 기준으로 **중복 지급을 막아야** 합니다.
* 확인(`confirmPendingPurchase`)하지 않은 결제는 앱을 실행할 때마다 다시 전달됩니다. iOS 는 확인하지 않은 결제를 자동 환불하지 않습니다.
* 정상적으로 결제 콜백(`1`)이 전달된 결제는 앱이 바로 완료 처리하며 보관 목록에 들어가지 않습니다.
* 대상은 `buy` 로 결제한 비구독 상품입니다. 항목의 `swingProductType` 은 비소모성 상품도 `'consume'` 으로 표시되므로 상품 종류 판단에 사용하지 마세요.
* 안드로이드와 같은 API 이므로, 한 코드로 두 플랫폼을 처리할 수 있습니다. (안드로이드는 항목에 `receipt` 대신 `purchaseToken` 으로 검증합니다. `purchase.platform == 'ios'` 로 구분하세요.)
{% endhint %}

## 서버 구현 권장 사항 <a href="#server-guide" id="server-guide"></a>

* **중복 지급 방지**: `transactionIdentifier` 를 지급 기록의 고유 키로 저장하고, 이미 지급한 거래는 다시 지급하지 마세요.
* **거래 검증**: App Store Server API 의 [Get Transaction Info](https://developer.apple.com/documentation/appstoreserverapi/get-transaction-info) 로 `transactionIdentifier` 의 결제를 확인하는 방식을 권장합니다. 영수증(`receipt`)을 Apple `verifyReceipt` 로 검증하는 방식은 Apple 이 지원 중단(deprecated)한 방식입니다.
* **고객 문의(CS) 확인**: 사용자가 Apple 에서 받은 영수증 메일의 주문 번호(Order ID)로 App Store Server API 의 [Look Up Order ID](https://developer.apple.com/documentation/appstoreserverapi/look-up-order-id) 를 조회하면, 실제 결제 여부와 거래 ID 를 확인할 수 있습니다.

## 버전별 동작 <a href="#version-matrix" id="version-matrix"></a>

| 환경                                         | 결제 결과가 전달되지 못했을 때       | `getPendingPurchases` 등 복구 API                                           | 회원 식별값(`options`)  |
| ------------------------------------------ | ----------------------- | ------------------------------------------------------------------------ | ------------------ |
| js lib `2026_12_01_001` 이상 + 이 업데이트가 반영된 앱 | 결제 보관 → 복구 API 로 전달     | 사용 가능                                                                    | 사용 가능              |
| 이전 js lib + 이 업데이트가 반영된 앱                  | 결제 보관 (웹에서 받을 방법 없음)    | 사용 불가                                                                    | 사용 불가              |
| js lib `2026_12_01_001` 이상 + 이전 앱          | 기존 동작 (결제 결과가 유실될 수 있음) | `getPendingPurchases` 는 `'[]'`, `confirmPendingPurchase` 는 `'0'` 을 즉시 반환 | 무시됨(콘솔 경고), 결제는 정상 |

{% hint style="info" %}
결제 중 앱을 벗어나는 사용자가 많은 서비스는 js lib 를 `2026_12_01_001` 이상으로 올리고 위 복구 코드를 적용하세요. 기존 결제 코드는 그대로 두어도 됩니다.
{% endhint %}

