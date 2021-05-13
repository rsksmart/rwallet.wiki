## 1. Switching environments

When you switch between production and dogfood on the same device. When you initially start the app, it connects to the server and "registers" which creates that token. So if you do that on production and then run the app against dogfood, it can sometime throw this error:

**- Error:**
```
ParseHelperProxy, propKey: fetchBlockHeights, error.code: 209, error.message:  Invalid session token
saga.js:381 initLiveQueryTransactionsRequest.fetchBlockHeights, error: Error: Invalid session token
    at handleError (RESTController.js:352)
    at tryCallOne (core.js:37)
    at core.js:123
    at JSTimers.js:298
    at _callTimer (JSTimers.js:152)
    at _callImmediatesPass (JSTimers.js:200)
    at Object.callImmediates (JSTimers.js:473)
    at MessageQueue.__callImmediates (MessageQueue.js:337)
    at MessageQueue.js:135
    at MessageQueue.__guard (MessageQueue.js:314)
```
**- Solution:**
To fix that particular error, you have to uninstall the app from the device/simulator and reinstall. Go through the setup process, which should create a new session token.