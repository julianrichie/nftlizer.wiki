There are two steps required to transfer the materialized item, the first one is **transfer NFT ownership** and the second one is **transfer tag ownership**, this action should be executed sequentially. You should wait for previous step for confirmation on the chain before executing the next step. All of this action is executed on the blockchain so make sure you have enough MATIC tokens for the gas fee (should be < 0.0001)

## ⚠️WARNING⚠️
1. Make sure to transfer the correct NFT and corresponding materialized item(tag) correctly, make sure both of the item(NFT & Materialized item) correspond to the same owner address.
2. Double even triple checks for the destination address, this action cannot be undone, once confirmed by the blockchain it's done, only the owner(wallet address) of the items can execute these steps on the blockchain, not even us the contract owner/creator.

## Transfer NFT Ownership
You can do this on our [website](https://nftlizer.com) or you can do it on any web3 enabled website(_the beauty of web3_) that implements ERC721/ERC1155 transfer protocol. Depends on the website you can just follow the UI / Onscreen instructions.

## Transfer Tag Ownership
1. Download NFC Tools app on [App Store](https://apps.apple.com/id/app/nfc-tools/id1252962749) or [Play Store](https://play.google.com/store/apps/details?id=com.wakdev.wdnfc)

2. Get UID of the tag using the Read Button. Use the value without the colon symbol
<img src="https://user-images.githubusercontent.com/1916616/192678140-e56dde0a-c060-4acb-85cf-00399880660b.jpg" width="400" />

3. Get Version of the tag by navigating to Other -> Advanced NFC commands and use 60 as the command. Use the value without space
<img src="https://user-images.githubusercontent.com/1916616/192678908-bfdb1f0a-74f8-4418-8233-26da2b975e6e.jpg" width="400" />

4. Visit our website for [Testnet](https://testnet.publishers.nftlizer.com/transfer_tag) and use the corresponding value as the input.
<img width="570" alt="Screen Shot 2022-09-28 at 10 15 20" src="https://user-images.githubusercontent.com/1916616/192679398-575a300b-5d47-4cd9-8570-06aee798414e.png">

Wait for network confirmation and done.