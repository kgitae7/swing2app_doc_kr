---
description: 스윙투앱 WebView 모듈(푸시전용)에 인앱결제 모듈을 Javascript API 로 구현하기
---

# 안드로이드 인앱결제 구현하기

스윙투앱에서 제공하는 웹뷰와 푸시전용 프로토타입의 앱을 제어할 수 있는 javascript API 입니다.

* 인앱 모듈은 프리미엄 사용자 또는 별도의 커스터마이징 및 플러그인 구매자에 한해서 이용이 가능합니다.
* 기본형과 무제한 이용권 사용자는 인앱을 이용할 수 없습니다.

공통적으로 아래의 js 파일을 include 하여 사용하시고 아래의 API 명세를 통해서

필요한 기능을 실행하시면 됩니다.

{% hint style="info" %}
공통 js 파일 HTML 파일에 아래의 js 파일을 포함시켜주세요
{% endhint %}

{% code overflow="wrap" %}
```html
<script src="https://pcdn2.swing2app.co.kr/swing_public_src/v3/2026_11_27_001/js/swing_app_on_web.js"></script>
```
{% endcode %}

{% hint style="success" %}
**js lib 2026\_11\_27\_001 업데이트 내용**

* **회원 식별값 전달**: 결제 시 회원 식별값(`obfuscatedAccountId`)을 함께 보낼 수 있습니다. 서버에서 Google 실시간 결제 알림(RTDN)으로 결제를 처리할 때 회원을 식별하는 데 사용합니다. ([바로가기](android-inapp-javascript.md#obfuscated-account-id))
* **미처리 구매 복구**: 외부 결제 앱(카카오페이 등)을 다녀오면서 페이지가 다시 로드되어 결제 콜백을 받지 못한 경우, 해당 결제 정보를 다시 받을 수 있습니다. ([바로가기](android-inapp-javascript.md#recover-purchases))
* **결제 대기(PENDING) 알림**: 결제가 아직 완료되지 않은 경우 응답 코드 `-100` 으로 알려줍니다.

신규 기능은 **js lib `2026_11_27_001` 이상**과 **이 업데이트가 반영되어 새로 빌드·배포된 앱**에서 사용할 수 있습니다. 이전 버전 앱에서는 신규 기능이 무시되며, 기존 결제 동작은 그대로 유지됩니다. ([버전별 동작](android-inapp-javascript.md#version-matrix))
{% endhint %}

## 안드로이드 인앱결제 구현 <a href="#android-inapp" id="android-inapp"></a>

### 결제 결과 콜백 공통 규칙 <a href="#callback-rule" id="callback-rule"></a>

`buy`, `buyAndType`, `subscribe` 는 결제가 끝나면 콜백 `function(responseCode, data)` 를 호출합니다.

* `responseCode` 는 **문자열**입니다. `==` 로 비교하거나 `String(responseCode)` 로 변환해서 비교하세요.
* `data` 는 결제 성공(`0`) 시 구매 정보 JSON 배열 **문자열**이므로 `JSON.parse(data)` 로 변환해서 사용합니다.
* 결제 성공 후에는 `purchaseToken` 을 서버로 보내 **서버에서 검증한 뒤** 상품을 지급하세요.

| 코드     | 의미                            | 처리                                                                                                                                |
| ------ | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `0`    | 결제 완료                         | `data` 의 `purchaseToken` 으로 서버에서 검증한 뒤 상품을 지급합니다.                                                                                 |
| `1`    | 사용자 취소                        | 안내 후 종료합니다.                                                                                                                       |
| `-100` | **결제 대기(PENDING)**            | 결제가 아직 완료되지 않았습니다. **상품을 지급하지 마세요.** 결제가 완료되면 `0` 으로 다시 전달되거나, [미처리 구매 복구](android-inapp-javascript.md#recover-purchases)로 전달됩니다. |
| `7`    | 이미 보유 중(ITEM\_ALREADY\_OWNED) | 이전 결제가 처리되지 않았을 수 있습니다. 앱이 미처리 구매를 확인하며, 복구된 구매는 `setRecoveredPurchaseListener` 또는 `getPendingPurchases` 로 전달됩니다.                 |
| `-1`   | 상품을 찾지 못했거나, 인앱결제를 사용할 수 없는 앱 | 두 번째 인자의 `reason` 값(예: `no product`)을 확인하세요. 상품 ID 와 구글 플레이 콘솔 등록 상태를 점검합니다.                                                      |
| 그 외    | 기타 오류                         | 아래 예제의 에러 코드 목록을 참고하세요.                                                                                                           |

{% hint style="warning" %}
결제 대기(`-100`) 상태에서는 상품을 지급하지 않습니다. 결제가 실제로 완료되어 `0` 이 전달된 뒤에만 지급하세요.
{% endhint %}

### 결제방식별 인앱 결제 구현하기

### (1) 소모성 상품 인앱 결제 구현 예제 <a href="#consume-product" id="consume-product"></a>

소모성 상품은 사용자가 구매한 후 소모되는 형태의 아이템을 의미합니다. 예를 들어, 게임에서 사용하는 코인이나 추가 생명, 비디오 스트리밍 서비스에서 사용할 수 있는 일회성 영상 시청권 등이 소모성 상품에 해당합니다.

#### 구글 플레이 스토어의 소모성 상품

구글 플레이 스토어에서 소모성 상품은 사용자가 구매한 후 일정량 소모되거나 사라지는 디지털 콘텐츠입니다. 이러한 상품은 구매 후 즉시 사용 가능하며, 사용자가 재구매할 수 있습니다.

(예: 게임 아이템, 충전 포인트 등)

#### 구현 예제

구현을 시작하기 전에, 구글 플레이 콘솔에서 소모성 상품을 생성하고, 해당 상품 ID를 준비합니다. 아래는 소모성 상품 결제를 스윙투앱 모듈에서 구현하는 코드의 예시입니다:

```javascript
var productId = 'test_product_id';
swingWebViewPlugin.app.inapp.buy(productId,
    function(responseCode,data) {
        console.log('responseCode : ' + responseCode + ', ret : ' + JSON.stringify(data));
        if( responseCode == 0 ) // 결제성공
        {
            // 값 예시(data)
            // [{
            //     "orderId": "GPA.3355-4848-8386-49751",
            //     "packageName": "com.hustay.swing.dededae603d0b4850bac7d4209309ce94",
            //     "productId": "testpd1",
            //     "purchaseTime": 1668091465146,
            //     "purchaseState": 0,
            //     "purchaseToken": "oljaodejfekfnhiddnefhmen.AO-J1OyIDgeuh3_XLdbmMaptYo81FidgEn3_n3zozmMfj4DqOn51RXY5U_XSeFOpDO4UplBiKsc59SVoPQjcp-jVTllJK_3P2ZMsPdzzBouc14jXN7DVLAg7tOFvKLjQ--HfGzIHpgKB",
            //     "quantity": 1,
            //     "acknowledged": false
            // }]

            console.log('originalData : ' + data );
            
            data = JSON.parse(data);
            var purchaseToken = data[0].purchaseToken;
            var productId = data[0].productId;

            console.log('purchaseToken : ' + purchaseToken );
            console.log('productId : ' + productId );

            // todo ( purchaseToken 을 서버로 보내 검증한 뒤 상품을 지급하세요. )
        }
        else if( responseCode == 1 )    // 취소
        {
            console.log('사용자 취소');
            // todo ( 사용자가 취소한 경우 처리하시면 됩니다. )
        }
        else if( responseCode == -100 ) // 결제 대기(PENDING)
        {
            console.log('결제 대기 중');
            // todo ( 결제가 아직 완료되지 않았습니다. 상품을 지급하지 말고 안내만 해주세요. )
        }
        else    // 기타 에러
        {
            console.log('기타 에러 에러코드 : ' + responseCode );
            // int SERVICE_TIMEOUT = -3;
            // int FEATURE_NOT_SUPPORTED = -2;
            // int SERVICE_DISCONNECTED = -1;
            // int SERVICE_UNAVAILABLE = 2;
            // int BILLING_UNAVAILABLE = 3;
            // int ITEM_UNAVAILABLE = 4;
            // int DEVELOPER_ERROR = 5;
            // int ERROR = 6;
            // int ITEM_ALREADY_OWNED = 7;
            // int ITEM_NOT_OWNED = 8;

            // todo ( 위의 에러 코드에 맞게 처리하시면 됩니다. )

        }
    })
```

이 코드는 사용자가 제품을 구매하려고 할 때 결제 API를 호출하고, 결제 성공 시 영수증을 처리하는 과정을 보여줍니다. 각 단계에서 발생할 수 있는 오류를 처리하여 사용자 경험을 향상시키는 것이 중요합니다.

{% hint style="info" %}
소모성 상품은 결제 결과가 웹에 전달되면 앱이 구매를 자동으로 소비(consume)합니다. 서버 검증과 지급은 `purchaseToken` 기준으로 중복 지급되지 않게 구현하세요. 서버에서 회원을 식별하려면 [회원 식별값 전달](android-inapp-javascript.md#obfuscated-account-id)을, 결제 후 페이지가 다시 로드되는 경우에 대비해서는 [미처리 구매 복구](android-inapp-javascript.md#recover-purchases)를 함께 적용하세요.
{% endhint %}

### (2) 비소모성 상품 인앱 결제 구현 예제 <a href="#none-consume-product" id="none-consume-product"></a>

비소모성 상품은 사용자가 구매한 후 소유하는 형태의 아이템을 의미합니다. 예를 들어, 디지털 컨텐츠 구매, 영화 구매, PDF 구매 등의 한번 구매후 소유권을 갖게되는 상품을 의미합니다.

#### 구글 플레이 스토어의 비소모성 상품

비소모성 상품은 한 번 구매하면 영구적으로 사용 가능한 상품을 말합니다. 예를 들어, 광고 제거 기능이나 특정 기능의 영구적인 해제 등이 해당됩니다. 비소모성 상품은 반복 구매가 불가능하여, 구매 완료 상태를 사용자 계정에 저장하고 관리해야 합니다.

(예: 유료 컨텐츠 구매, 영화 다운로드 등)

#### 구현 예제

구현을 시작하기 전에, 구글 플레이 콘솔에서 비소모성 상품을 생성하고, 해당 상품 ID를 준비합니다. 아래는 비소모성 상품 결제를 스윙투앱 모듈에서 구현하는 코드의 예시입니다:

```javascript
var productId = 'test_product_id';
swingWebViewPlugin.app.inapp.buyAndType(productId,'none-consume',
    function(responseCode,data) {
        console.log('responseCode : ' + responseCode + ', ret : ' + JSON.stringify(data));
        if( responseCode == 0 ) // 결제성공
        {
            // 값 예시(data)
            // [{
            //     "orderId": "GPA.3355-4848-8386-49751",
            //     "packageName": "com.hustay.swing.dededae603d0b4850bac7d4209309ce94",
            //     "productId": "testpd1",
            //     "purchaseTime": 1668091465146,
            //     "purchaseState": 0,
            //     "purchaseToken": "oljaodejfekfnhiddnefhmen.AO-J1OyIDgeuh3_XLdbmMaptYo81FidgEn3_n3zozmMfj4DqOn51RXY5U_XSeFOpDO4UplBiKsc59SVoPQjcp-jVTllJK_3P2ZMsPdzzBouc14jXN7DVLAg7tOFvKLjQ--HfGzIHpgKB",
            //     "quantity": 1,
            //     "acknowledged": false
            // }]

            console.log('originalData : ' + data );
            
            data = JSON.parse(data);
            var purchaseToken = data[0].purchaseToken;
            var productId = data[0].productId;

            console.log('purchaseToken : ' + purchaseToken );
            console.log('productId : ' + productId );

            // todo ( purchaseToken 을 서버로 보내 검증한 뒤 상품을 지급하세요. )
        }
        else if( responseCode == 1 )    // 취소
        {
            console.log('사용자 취소');
            // todo ( 사용자가 취소한 경우 처리하시면 됩니다. )
        }
        else if( responseCode == -100 ) // 결제 대기(PENDING)
        {
            console.log('결제 대기 중');
            // todo ( 결제가 아직 완료되지 않았습니다. 상품을 지급하지 말고 안내만 해주세요. )
        }
        else    // 기타 에러
        {
            console.log('기타 에러 에러코드 : ' + responseCode );
            // int SERVICE_TIMEOUT = -3;
            // int FEATURE_NOT_SUPPORTED = -2;
            // int SERVICE_DISCONNECTED = -1;
            // int SERVICE_UNAVAILABLE = 2;
            // int BILLING_UNAVAILABLE = 3;
            // int ITEM_UNAVAILABLE = 4;
            // int DEVELOPER_ERROR = 5;
            // int ERROR = 6;
            // int ITEM_ALREADY_OWNED = 7;
            // int ITEM_NOT_OWNED = 8;

            // todo ( 위의 에러 코드에 맞게 처리하시면 됩니다. )

        }
    })
```

이 코드는 사용자가 제품을 구매하려고 할 때 결제 API를 호출하고, 결제 성공 시 영수증을 처리하는 과정을 보여줍니다. 각 단계에서 발생할 수 있는 오류를 처리하여 사용자 경험을 향상시키는 것이 중요합니다.

{% hint style="info" %}
비소모성 상품은 결제 결과가 웹에 전달되면 앱이 구매 확정(acknowledge)을 자동으로 처리합니다. 구매 확정이 3일 안에 이루어지지 않으면 Google Play 가 자동으로 환불하므로, 결제 후 페이지가 다시 로드되는 경우에 대비해 [미처리 구매 복구](android-inapp-javascript.md#recover-purchases)를 함께 적용하세요.
{% endhint %}

### 구글 플레이 스토어 인앱 결제 구독 상품 설명 <a href="#sub-product" id="sub-product"></a>

구글 플레이 스토어의 인앱 결제 구독은 사용자가 특정 기간 동안 지속적으로 서비스를 사용할 수 있도록 하는 결제 모델입니다. 구독 상품은 주로 정기적인 콘텐츠 업데이트가 있는 앱에서 활용됩니다. 구독 모델은 고객 유지율을 높이고, 안정적인 수익 창출을 도와줍니다.

#### 구독 상품 예제 코드

구독 상품 결제를 처리할 때 아래와 같은 예제를 참고할 수 있습니다:

```javascript
var productId = 'test_product_id';
swingWebViewPlugin.app.inapp.subscribe(productId,
    function(responseCode,data) {
        console.log('responseCode : ' + responseCode + ', ret : ' + JSON.stringify(data));
        if( responseCode == 0 ) // 성공
        {
            // 값 예시(data)
            // [{
            //     "orderId": "GPA.3355-4848-8386-49751",
            //     "packageName": "com.hustay.swing.dededae603d0b4850bac7d4209309ce94",
            //     "productId": "testpd1",
            //     "purchaseTime": 1668091465146,
            //     "purchaseState": 0,
            //     "purchaseToken": "oljaodejfekfnhiddnefhmen.AO-J1OyIDgeuh3_XLdbmMaptYo81FidgEn3_n3zozmMfj4DqOn51RXY5U_XSeFOpDO4UplBiKsc59SVoPQjcp-jVTllJK_3P2ZMsPdzzBouc14jXN7DVLAg7tOFvKLjQ--HfGzIHpgKB",
            //     "quantity": 1,
            //     "acknowledged": false
            // }]

            console.log('originalData : ' + data );
            
            data = JSON.parse(data);
            var purchaseToken = data[0].purchaseToken;
            var productId = data[0].productId;

            console.log('purchaseToken : ' + purchaseToken );
            console.log('productId : ' + productId );


            // 결제 결과가 웹에 전달되면 앱이 구매 확정(acknowledge)을 자동으로 처리합니다.
            // 서버에서 purchaseToken 으로 구매를 검증한 뒤 이용권을 지급하세요.
            // purchaseToken 을 이용해서 향후에도 유효한 구매인지 확인할 수 있다.
            // 서버에서 Google API 로 직접 구매 확정을 하는 경우에도 문제없습니다. (이미 확정된 구매에 대한 오류 응답은 무시하세요.)
            // 구매 확정이 3일 안에 이루어지지 않으면 Google Play 가 자동으로 환불합니다.
            // 구매확정 backend 구현은 아래의 API 를 참고하시면 됩니다.
            // https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptions/acknowledge
            // API의 subscriptionId 파라미터는 productId와 같은 값이다.
        }
        else if( responseCode == 1 )    // 취소
        {
            console.log('사용자 취소');
            // todo ( 사용자가 취소한 경우 처리하시면 됩니다. )
        }
        else if( responseCode == -100 ) // 결제 대기(PENDING)
        {
            console.log('결제 대기 중');
            // todo ( 결제가 아직 완료되지 않았습니다. 이용권을 지급하지 말고 안내만 해주세요. )
        }
        else    // 기타 에러
        {
            console.log('기타 에러 에러코드 : ' + responseCode );
            // int SERVICE_TIMEOUT = -3;
            // int FEATURE_NOT_SUPPORTED = -2;
            // int SERVICE_DISCONNECTED = -1;
            // int SERVICE_UNAVAILABLE = 2;
            // int BILLING_UNAVAILABLE = 3;
            // int ITEM_UNAVAILABLE = 4;
            // int DEVELOPER_ERROR = 5;
            // int ERROR = 6;
            // int ITEM_ALREADY_OWNED = 7;
            // int ITEM_NOT_OWNED = 8;

            // todo ( 위의 에러 코드에 맞게 처리하시면 됩니다. )

        }
    });
```

위의 코드에서는 사용자가 구독을 구매하려고 할 때 결제 API를 호출하고, 결제가 성공적으로 완료되면 관련 데이터를 처리합니다. 구독 상태를 지속적으로 확인하고 갱신하여 사용자가 콘텐츠를 지장 없이 사용할 수 있도록 보장합니다.

{% hint style="info" %}
결제 결과 콜백이 도착하지 못한 경우(외부 결제 앱 이동 중 페이지가 다시 로드된 경우 등)에는 앱이 구매를 자동 확정하지 않고 보관합니다. 이 구매는 [미처리 구매 복구](android-inapp-javascript.md#recover-purchases)로 받아 서비스에 반영한 뒤 `confirmPendingPurchase` 를 호출해야 확정됩니다.
{% endhint %}

### 회원 식별값(obfuscatedAccountId) 전달 <a href="#obfuscated-account-id" id="obfuscated-account-id"></a>

결제 시 서비스의 회원 식별값을 Google Play 에 함께 전달할 수 있습니다. 서버가 Google 실시간 결제 알림(RTDN)으로 결제를 처리할 때, 결제 정보만으로 어떤 회원의 결제인지 매칭하는 데 사용합니다.

`buy`, `buyAndType`, `subscribe`, `autoSubscribe` 의 **마지막 선택 인자 `options`** 로 전달합니다. 생략하면 기존과 동일하게 동작합니다.

```javascript
// 회원 식별값: 서버에서 발급한 난독화(해시) 값을 사용하세요.
var options = { obfuscatedAccountId: 'SERVER_ISSUED_OPAQUE_USER_ID' };

// 소모성
swingWebViewPlugin.app.inapp.buy(productId, callback, options);

// 비소모성
swingWebViewPlugin.app.inapp.buyAndType(productId, 'none-consume', callback, options);

// 구독
swingWebViewPlugin.app.inapp.subscribe(productId, callback, options);
```

문자열을 직접 넘겨도 됩니다. 예: `swingWebViewPlugin.app.inapp.subscribe(productId, callback, 'SERVER_ISSUED_OPAQUE_USER_ID')`

{% hint style="danger" %}
이메일, 전화번호, 이름 등 **개인정보를 그대로 넣지 마세요.** 서버에서 발급한 난독화 값이나 해시 값을 사용하세요.
{% endhint %}

#### 서버에서 회원 식별값 확인하기

RTDN 으로 받은 `purchaseToken` 으로 Google Play Developer API 를 조회하면 결제 시 전달한 값을 돌려받을 수 있습니다.

| 상품 종류    | API                             | 응답 필드                                                    |
| -------- | ------------------------------- | -------------------------------------------------------- |
| 소모성/비소모성 | `purchases.products.get`        | `obfuscatedExternalAccountId`                            |
| 구독       | `purchases.subscriptionsv2.get` | `externalAccountIdentifiers.obfuscatedExternalAccountId` |

#### 지원 여부 확인

```javascript
if (swingWebViewPlugin.app.inapp.isAccountIdSupported()) {
    // 회원 식별값 전달 가능 (신규 앱)
} else {
    // 이전 버전 앱: 회원 식별값은 무시되고 결제는 정상 진행됩니다.
}
```

* 이전 버전 앱에서는 회원 식별값이 전달되지 않습니다. 서버는 식별값이 없는 결제도 처리할 수 있어야 합니다.
* iOS 에서는 이 값이 사용되지 않습니다.

### 결제 결과를 받지 못했을 때: 미처리 구매 복구 <a href="#recover-purchases" id="recover-purchases"></a>

카카오페이 등 외부 결제 앱을 다녀오는 동안 앱이 백그라운드에 오래 머물면, 돌아왔을 때 페이지가 다시 로드되어 `buy`/`subscribe` 에 넘긴 콜백이 사라질 수 있습니다. 이 경우 결제는 완료되었지만 웹은 결과를 받지 못합니다.

앱은 이런 구매를 **확정(acknowledge)하지 않은 채** 보관합니다. 웹이 아래 API 로 다시 받아 서비스에 반영한 뒤 확인을 알려주면, 그때 앱이 구매를 확정합니다.

{% hint style="warning" %}
**확인(`confirmPendingPurchase`)을 호출하지 않은 구매는 확정되지 않으며, Google Play 가 3일 뒤 자동으로 환불합니다.** 서비스에 반영하기 전에 확정하면 결제만 되고 이용권이 지급되지 않는 문제가 생길 수 있어 이렇게 동작합니다.
{% endhint %}

#### 처리 흐름

1. 페이지가 로드될 때마다 `getPendingPurchases` 를 호출해 보관된 구매를 받습니다.
2. 각 구매의 `purchaseToken` 으로 서버에서 검증하고 이용권을 지급합니다.
3. 서버 반영이 끝나면 `confirmPendingPurchase(purchaseToken)` 를 호출합니다. 앱이 구매를 확정하고 보관 목록에서 지웁니다.

#### API

| 함수                                                | 설명                                                                                                                                                                                                                             |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `getPendingPurchases(callback)`                   | 웹으로 전달되지 못한 구매 목록을 받습니다. `callback(purchasesJson)` 의 인자는 구매 정보 JSON 배열 문자열이며, 없으면 `'[]'` 입니다. 각 항목에는 기존 구매 정보(`orderId`, `productId`, `purchaseToken` 등)와 `swingProductType`(`consume`, `none-consume`, `subscribe`)이 들어 있습니다. |
| `confirmPendingPurchase(purchaseToken, callback)` | 서버 반영을 마친 구매를 확인합니다. 앱이 구매를 확정(구독·비소모성) 또는 소비(소모성)하고 보관 목록에서 지웁니다. `callback(responseCode, purchaseToken)`                                                                                                                     |
| `setRecoveredPurchaseListener(callback)`          | 페이지가 열려 있는 동안 앱이 미처리 구매를 새로 찾으면 `callback(purchasesJson)` 으로 알려줍니다. (예: 결제 대기였던 구매가 완료된 경우, 결제 앱에서 돌아온 경우)                                                                                                                     |
| `isPendingPurchasesSupported()`                   | 앱이 미처리 구매 복구를 지원하는지 확인합니다.                                                                                                                                                                                                     |

`confirmPendingPurchase` 의 `responseCode`:

| 코드  | 의미                              | 처리                                              |
| --- | ------------------------------- | ----------------------------------------------- |
| `0` | 확정 완료                           | 완료입니다.                                          |
| `8` | 이미 Google Play 에 없는 구매(환불/취소 등) | **지급하지 마세요.** 이미 지급했다면 회수 여부를 서버에서 판단하세요.       |
| 그 외 | 실패                              | 보관이 유지되므로 다음 `getPendingPurchases` 에서 다시 전달됩니다. |

#### 예제 코드

```javascript
var inapp = swingWebViewPlugin.app.inapp;

// 1) 페이지가 로드될 때마다 미처리 구매를 조회합니다.
window.addEventListener('load', function () {
    inapp.getPendingPurchases(function (purchasesJson) {
        grantPurchases(JSON.parse(purchasesJson));
    });
});

// 2) 페이지가 열려 있는 동안 새로 복구된 구매도 받습니다.
inapp.setRecoveredPurchaseListener(function (purchasesJson) {
    grantPurchases(JSON.parse(purchasesJson));
});

// 3) 서버에 반영하고, 성공한 건만 확인합니다.
function grantPurchases(purchases) {
    purchases.forEach(function (purchase) {
        fetch('https://your-server.com/api/verify-purchase', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                productId: purchase.productId,
                purchaseToken: purchase.purchaseToken,
                orderId: purchase.orderId
            })
        })
        .then(function (res) { return res.json(); })
        .then(function (result) {
            if (result.success) {
                // 서버 반영이 끝난 뒤에만 확인합니다.
                inapp.confirmPendingPurchase(purchase.purchaseToken, function (code, token) {
                    // '0' 확정 완료, '8' 이미 Google Play 에 없음, 그 외 실패(다음에 다시 전달됨)
                    console.log('confirm ' + token + ' -> ' + code);
                });
            }
        });
    });
}
```

{% hint style="info" %}
* 같은 구매가 여러 번 전달될 수 있으므로, 서버는 `purchaseToken` 기준으로 **중복 지급을 막아야** 합니다.
* 정상적으로 결제 콜백(`0`)이 전달된 구매는 앱이 바로 확정하며 보관 목록에 들어가지 않습니다.
* 보관된 구매는 Google Play 에서 환불·취소·소비되면 자동으로 정리되며, 최대 30일, 50건까지 보관합니다.
* 서버에서 RTDN 으로 결제를 처리하는 경우에는 서버가 Google API 로 직접 구매를 확정해도 됩니다. 이때 회원 식별값(`obfuscatedAccountId`)을 함께 전달하면 회원 매칭이 가능합니다.
{% endhint %}

### 구글 플레이 스토어 구독 여부 체크 <a href="#check-subscribe" id="check-subscribe"></a>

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

### 버전별 동작 <a href="#version-matrix" id="version-matrix"></a>

| 환경                                          | `options`(회원 식별값)  | `getPendingPurchases` 등 복구 API                                           | `-100`(결제 대기) 응답 |
| ------------------------------------------- | ------------------ | ------------------------------------------------------------------------ | ---------------- |
| js lib `2026_11_27_001` 이상 + 업데이트가 반영된 신규 앱 | 사용 가능              | 사용 가능                                                                    | 전달됨              |
| js lib `2026_11_27_001` 이상 + 이전 앱           | 무시됨(콘솔 경고), 결제는 정상 | `getPendingPurchases` 는 `'[]'`, `confirmPendingPurchase` 는 `'0'` 을 즉시 반환 | 전달되지 않음          |
| 이전 js lib + 신규 앱                            | 사용 불가              | 사용 불가 (콜백 미전달 시 앱이 구매를 보관하고 구매 확정은 하지 않음)                                | 전달됨              |

{% hint style="info" %}
이전 js lib 를 쓰는 페이지에서는 미처리 구매를 웹에서 받을 방법이 없으므로, 보관된 구매가 확정되지 않고 3일 뒤 환불될 수 있습니다. 외부 결제 앱 이용이 많은 서비스는 js lib 를 `2026_11_27_001` 이상으로 올리고 위 복구 코드를 적용하세요.
{% endhint %}
