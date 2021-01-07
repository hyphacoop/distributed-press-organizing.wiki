The distributed web enables us to share content that **resist centralized forms of censorship**. Since verifiable content can be received from multiple origins, as in BitTorrent, mass censorship techniques commonly used in political censorship become less effective, while self-censorship and social filtering may be weakened with opportunities for peer-to-peer content sharing among trusted circles. One such examples of distributed web publishing is the [Uncensorable Wikipedia on IPFS](https://blog.ipfs.io/24-uncensorable-wikipedia/) in response to the Turkish government's restricting of access to Wikipedia in 2017.

Distributed Press uses [IPFS](https://ipfs.io) and [Hypercore](https://hypercore-protocol.org) as our initial content sharing protocols. In addition to the familiar `https`, you can view our published content using the `ipfs` and `hypercore` schemes on compatible browsers.

Here is an example of our website, `staging.compost.digital`, published using Distributed Press. It can be viewed on the Hypercore network at `hyper://staging.compost.digital` using [Beaker](https://beakerbrowser.com) and [Agregore](https://github.com/AgregoreWeb/agregore-browsers) browsers:

<img src="https://github.com/hyphacoop/distributed-press-organizing/raw/master/images/desktop-agregore-hypercore.png" width="500">

On the IPFS network, the same website can be accessed at `ipns://staging.compost.digital` using Firefox and Chrome with the [IPFS Companion](https://docs.ipfs.io/install/ipfs-companion/), or [Opera for Android](https://www.opera.com/mobile/opera-for-android). In this example, we are viewing a particular version of the website identified by the content ID (instead of the domain name) shown at the address bar:

<img src="https://github.com/hyphacoop/distributed-press-organizing/raw/master/images/android-opera-ipfs.png" width="200">

Another option is to use a public HTTP gateway to view these content from the IPFS and Hypercore networks:

<img src="https://github.com/hyphacoop/distributed-press-organizing/raw/master/images/desktop-firefox-http-ipns.png" width="500">

You can try the HTTP gateways we operate at Distributed Press:

- https://ipfs.distributed.press/ipns/staging.compost.digital/
- https://hyper.distributed.press/staging.compost.digital/

Even though we are using `https` here, the content still originate from the distributed networks, which means you can view the same content via the [ipfs.io gateway](https://ipfs.io/ipns/staging.compost.digital/), the [ipfs.deprecated.systems gateway](https://ipfs.deprecated.systems/ipns/staging.compost.digital/), and any other! Since anyone can operate a gateway, the content is still highly available and resistant against mass censorship.

These new protocols of digital distribution also make **content resistant to tampering**, and **archives with version history** can be easily replicated across networks and made highly available for global access. These same features for archival also allow creator works to be made highly available on the web while **avoiding dependence on proprietary content platforms** that hold these content to profit from their social networks.