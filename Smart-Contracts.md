# Genutzte Libraries, Verzeichnisse und Tutorials für Smart Contracts
Library: [OpenZeppelin](https://github.com/OpenZeppelin/openzeppelin-solidity)

 
[Beschreibung der einzelnen ERC721 Funktionen](https://medium.com/blockchannel/walking-through-the-erc721-full-implementation-72ad72735f3c)

[CryptoVipers Tutorial](https://medium.com/openberry/erc721-vue-js-cryptokitties-like-dapp-in-under-10-minutes-5115efc9e0bb)


# Open Zeppelin, ERC721

balanceOf( _owner ) — Returns the number of tokens in a specific _owner’s wallet.

ownerOf( _tokenId ) — Returns the wallet address of the specific token’s owner.

totalSupply() — Returns the total amount of tokens created

transfer( _to, _tokenId ) — Transfers token with _tokenId from sender’s wallet to a specific wallet.

takeOwnership( _tokenId ) — Claims the ownership of a given token ID

approve( _to, _tokenId ) — Approves another address to claim for the ownership of the given token ID

# Hauptbefehle 

`*projectlocation* truffle compile`

`*projectlocation* truffle migrate`

`*projectlocation* npm run dev`