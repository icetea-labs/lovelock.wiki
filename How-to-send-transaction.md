Although it is easy to send transaction with `@iceteachain/web3`, LoveLock requires some attention:
1. If `sessionData` is not available, the app will try to log you on using saved browser password
2. If that is not possible, a password prompt dialog will be presented

If #1 and #2 succeed, the transaction will continue. That is, if user click "Like" and then being interrupted with the password prompt, the 'like' transaction should continue automatically after he/she enter a correct password.

In addition, it is common to upload some photos/content to IPFS first then send transaction later. Because it is better for the IPFS action and blockchain action to succeed or fail together, the password prompt, if any, must be shown BEFORE the IPFS upload.

So, it is better to use transaction helpers.

## To send transaction only (no IPFS)

1. For function component (pure component, hook component)
> Use `useTx` hook
```js
import { useTx } from '../../helper/hooks'
function StupidComponent(props) {
  const tx = useTx()
  
  // ...
  tx.sendCommit('editMemory', 0, 'xxx').then(r => showSnackBar('Succeeded'))
  // ...
}
```

2. For traditional components
> Use `sendTxWithAuthen`
```js
import { sendTxWithAuthen } from '../../helper/hooks'

class SmartComponent extends React.Component {

// ...
sendTxWithAuthen(this.props, 'editMemory', 0, 'xxx').then(r => showSnackBar('Succeeded'))
// ...
}
```
The first param passed to `sendTxWithAuthen` must contain `{ tokenKey, address, tokenAddress, dispatch }`, these data items are fetched from Redux (`state.account.tokenKey/address/tokenAddress`).

## To upload IPFS and then send transaction
> Use `ensureToken`

Note: this method can also be used when there is no file to upload to IPFS.

```js
import { ensureToken, sendTransaction } from '../../../helper/hooks'
import { useSelector, useDispatch } from 'react-redux'

const tokenAddress = useSelector(state => state.account.tokenAddress)
const tokenKey = useSelector(state => state.account.tokenKey)
const address = useSelector(state => state.account.address)
const dispatch = useDispatch()

const uploadThenSendTx = async txOptions => {
  txOptions = txOptions || { address, tokenAddress }
  const hash = await saveBufferToIpfs(filesBuffer)
  return sendTransaction(txOptions, 'editMemory', 0, 'xxx', { hash: [hash] }).then(r => showSnackBar('Succeeded'))
}

ensureToken({ tokenKey, dispatch }, uploadThenSendTx).then(r => showSnackBar('Succeeded'))
```