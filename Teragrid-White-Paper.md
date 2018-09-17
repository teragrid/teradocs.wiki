# A Highly Practical Blockchain To Revolutionize Platform-Based Economy

[![Documentation chat](https://img.shields.io/badge/gitter-Docs%20chat-4AB495.svg)](https://gitter.im/teragrid/documentation)

> An introductory paper to Teragrid, introduced before launch, which is maintained.

# Abstract.
Blockchain technology has been booming with a dozen of prevailing blockchain infrastructures or platforms since a couple of years ago, as much fueled by cryptocurrency speculators. Apart from cryptocurrencies, admitted that blockchain has made a significant leap forward from its original founder - Bitcoin, however there is still a huge gap between the technology development and its adoption in reality.  There exist some main reasons to cause/explain the issue, including costliness, scalability and deployability problem.
This paper introduces new blockchain Teragrid, which is a highly practical blockchain and novel infrastructure in order to seal the gap between blockchain development and its real-life adoption by enabling rapid development and painless deployment of blockchain technology in a wide range of business sectors. Teragrid provides a reasonable solution to tackle the current blockchain problems by building an infrastructure/platform with much deliberation on low cost, high scalability and customizability with modularity approach, firm security and privacy with multi-league concept,  high deployability and adoptability with a built-in decentralized application Parkhill MVC (a.k.a Model-View-Controller) Framework.

Copyright © 2018 Teragrid

Without permission, anyone may use, reproduce or distribute any material in this white paper for non-commercial and educational use (i.e., other than for a fee or for commercial purposes) provided that the original source and the applicable copyright notice are cited.

Table of Contents
=================

   * [Introduction](#introduction)
   * [Motivation](#motivation)
      * [Existing Blockchain Problems](#existing-blockchain-problems)
         * [Marketplace/Platform-based economy problems](#marketplaceplatform-based-economy-problems)
      * [A Highly Practical Multi-Chain Platform](#a-highly-practical-multi-chains-platform)
         * [Technological Contributions](#technological-contributions)
         * [Business Contributions](#business-contributions)
   * [Teragrid Design](#teragrid-design)
      * [Multi-chain Support and Privacy Protection with Leagues and Cells](#multi-chain-support-and-privacy-protection-with-leagues-and-cells)
      * [Consensus Protocols in Teragrid](#consensus-protocols-in-teragrid)
      * [Parkhill Framework](#parkhill-framework)
         * [Core Container](#core-container)
         * [LawMaker: A Consensus Definition Built-in Tool](#lawmaker-a-consensus-definition-built-in-tool)
         * [DealMaker: Dcodes Template Builder](#dealmaker-dcodes-template-builder)
         * [D-LeagueChain](#d-leaguechain)
         * [Parkhill MVC Framework](#parkhill-mvc-framework)
         * [Payment Gateway](#payment-gateway)
      * [Teragrid Components and APIs](#teragrid-components-and-apis)
      * [Market Research and Analysis](#market-research-and-analysis)
         * [Comparison​ ​To​ The ​Existing​ Blockchain Infrastructures](#comparison-to-the-existing-blockchain-infrastructures)
         * [Comparison​ ​To​ The ​Existing​ Blockchain Characteristics](#comparison-to-the-existing-blockchain-characteristics)
         * [Comparison​ ​To​ ​The Existing​ Blockchain Functionality](#comparison-to-the-existing-blockchain-functionality)
   * [Teragrid Business Ecosystem](#teragrid-business-ecosystem)
      * [TeraCoin: Teragrid Cryptocurrency](#teracoin-teragrid-cryptocurrency)
      * [TeraWallet: Teragrid Wallet](#terawallet-teragrid-wallet)
      * [TeraTalk: A Secure Message Platform Integrated in Teragrid](#teratalk-a-secure-message-platform-integrated-in-teragrid)
      * [TeraReal: A Decentralized Real Estate Platform](#terareal-a-decentralized-real-estate-platform)
      * [TeraFund: A Decentralized Crowdfunding Platform](#terafund-a-decentralized-crowdfunding-platform)
      * [TeraInsure:  A Blockchain-based Insurance Platform](#terainsure--a-blockchain-based-insurance-platform)

   * [Limitation and Conclusion](#limitation-and-conclusion)

# Introduction

The idea of the first decentralized application in form of a digital currency building with blockchain technology was dated back in 2008 in the well-known whitepaper of Bitcoin authored by Satoshi Nakamoto. Subsequently, its first implementation came to life after one year in 2009, which finally proved that Bitcoin could successfully solve the double-spending problem without a need for trusted authorities or institutions. Even with its magnificent success, Bitcoin had been still known in a narrow business sector - finance as a cryptocurrency until 5 years later. By advent of a new blockchain platforms or infrastructures such as Ethereum in 2014, which allows to develop a wider range of decentralized applications not only cryptocurrencies, the new blockchain technology by the time considered as blockchain 2.0 had become the mainstream alongside with other leading technologies such as AI, IOT and VR to move our society forward. As a result, since its first original paper Bitcoin had opened a new horizontal for applying blockchain technology to many other industries to decentralize and automate our society as one.

Before the emerging of blockchain, the world has been witnessing the emerging and thriving of platform-based economy such as Ebay, Amazon or Alibaba. Those are online matchmakers or marketplaces which are labeled as centralized economy models. Platform-based economy has been developed and transformed through some new forms from its original version, such as social networks and achieved its peak with sharing economy model. Some top candidates of the next versions of platform-based economy include Facebook, Google, Youtube, Craiglist, Uber, AirBnb to name a few. As a matter of fact, the world we live has been driven and relied heavily on those platform-based economy models. However, it comes with its own risks and intrinsic problems.

# Motivation

## Existing Blockchain Problems

According to coinmarketcap.com, by the time writing the paper there are 1629 cryptocurrencies listed on the main crypto exchanges around the world. Many of them are decentralized applications issuing their own tokens built on top of Ethereum, or customized blockchain infrastructures originated from Ethereum. Ethereum is one of the most adopting blockchain platforms, however, the fee to use its network services is still very high for many businesses to afford. High cost is not only the hindrance which prevents blockchain technology from being adopted widely in reality. That seems diverge from one of its original principles, which is to reduce cost by cutting off the trusted authority in its transactions. In addition, Bitcoin, Ethereum and other public blockchains are facing their own fundamental problem - scalability. Currently, the transaction processing capacity maximum of Bitcoin is estimated between 3.3 and 7 transactions per second, meanwhile by doing a little bit better Ethereum can only process roughly up to 15-30 transactions [[1](https://en.wikipedia.org/wiki/Bitcoin_scalability_problem)] [[2](https://www.coindesk.com/information/will-ethereum-scale/)]. Compared to theirs traditional rivals such as Visa and Mastercard, obviously public blockchains still have a long way to strive for their ultimate goal to decentralize completely while achieve scalability. Not only throughput of those blockchains is still a remarkable problem, but also is storage of the public ledger. Only from January 2016 to January 2017, the Bitcoin blockchain grew from 50 GB to 100 GB [[3](https://en.wikipedia.org/wiki/Blockchain)]. Now Ethereum is facing the same problem. With the speed of at least doubling storage size every year, then this would be a strenuous problem to deal with in the public blockchains. Sharding approach would ease the pain but cannot cure it due to whether they want to violate the pure decentralization principle in blockchain or not. 

Scalability of a blockchain is heavily affected by its consensus algorithm and system architecture. Consensus algorithm Proof of Work (PoW) which is used widely in early blockchain infrastructures such as Bitcoin and Ethereum, has been proved energy-inefficiency and poor performance [[4](https://spectrum.ieee.org/energy/policy/the-ridiculous-amount-of-energy-it-takes-to-run-bitcoin)].  Proof of Stack (PoS) is a promising consensus algorithm which is being taken into account for replacing its predecessor  PoW, however, it otherwise would pose serious security problems if applied to a public blockchain [[5](https://medium.com/@hugonguyen/proof-of-stake-the-wrong-engineering-mindset-15e641ab65a2)]. Another factor, which is system architecture also plays a crucial role to blockchain scalability. Blockchain is a software system, thus it has to follow software design principles. Both Bitcoin and Ethereum are built with monolithic architecture, which is provenly hard to scale and customize their systems. For modern software architecture design, monolithic is considered as a bad practice [[6](https://www.nginx.com/blog/introduction-to-microservices/)]. 

Unfriendly to use and time-consuming to develop a decentralized application are two of several reasons for why blockchain is still challenging to be adopted broadly by businesses and common users. Most of well-known programmable blockchains such as Ethereum, are lacking of a decentralized application Model-View-Controller (MVC) framework as seen mostly in every high-level programing language. MVC frameworks enable rapid development and easy deployment of a software application. MVC is a classic software architecture paradigm, which helps build a loosely-coupling software systems in order to achieve high maintainability and improve security and performance [[7](https://en.wikipedia.org/wiki/Model–view–controller)]. In addition, MVC design paradigm enables parallel software development, consequently, it boosts developers’ productivity. Since MVC design model has been used widely among software developers, applying it helps reduce learning-curve of a MVC-based system. 

Public blockchains focus their attention on transparency rather than privacy. Transparency is applaudable for some businesses, but it would be valued less for other ones. For those businesses, privacy is vital and more important than transparency. For example, in finance and banking they do not want to share and publish their own customer information and their transactions to their rivals. But still, they cherish the highly secure and history-irreversible characteristic that blockchain technology possesses. Therefore, applying blockchain technology to finance and banking systems in particular needs to be considered with a much care of privacy. In some blockchain networks with handling mostly micro-transactions, to accomplish a full transparency every single transition will need to be broadcasted to all nodes in the whole network. That in fact would hurt the system throughput or scalability hardly.

Blockchain is built to be fault-tolerant and highly-stable. Bitcoin with consensus PoW is theoretically capable of resisting the less-than 51% attack [[1](https://bitcoin.org/bitcoin.pdf)]. It means that, Bitcoin is still be able to function well even having up to ½ number of malicious nodes in the network. Other trustless blockchain infrastructures with built-in consensus PoS, theoretically would be able to survive with up to ⅓ number of malicious nodes in the networks [[8](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQs#what-is-proof-of-stake)]. IBM Hyperledger Fabric or Intel Sawtooth, which is a permissioned blockchain, is designed and built for businesses with much care for privacy, performance and safety with certification mechanism [[9](https://www.ibm.com/blockchain/hyperledger)] [[10](https://wiki.hyperledger.org/projects/sawtooth)]. However, by relying extremely on its underlayer network infrastructure including Google Kubernetes and Docker Swarm, it not only causes the system difficult to setup and maintain, but also does it expose a serious security problem. Both of those container-orchestration systems use distributed key-value stores, like Zookeeper, etcd, and consul, which use non-Byzantine-Fault-Tolerance(non-BFT) consensus. Each key-value store with a slightly different implementation, generally provides basic services to distributed systems, such as dynamic configuration, service discovery, locking, leader-election and more. Those systems are designed to tolerate crash failures in up to ½ nodes or machines in their typical cluster [[11](https://ieeexplore.ieee.org/document/1674598/)]. Despite that, even a single Byzantine fault can destroy those systems, since all of them are non-BFT.
	
### Marketplace/Platform-based economy problems

Marketplaces or platforms are centralized business model, in which all user data and transactions are stored, processed and owned by the platform owners or builders. Centralization is monarchical in nature, therefore it is in the position to set its own rules and leave its customers both partners and users in passive situations. Unlike decentralized business model with more democracy, customers both sellers and buyers  in centralized marketplaces have a little voice to drive the platform development, even they play a very significant role to decide the success of a platform. For example, every time Google changes their ranking algorithm, or Facebook updates their strategy of newsfeed display, that in fact would harm their partners and users a lot. Users and partners have no control on that decision which is critical to them. Moreover, centralization means that there exists single point of failure. If the centralized entity fails any service dependency that customers have also fails. And if the marketplace owners corrupt, then your whole business relied on it would be totally impacted.

In centralized marketplaces, user or customer data is vital to their business. The collected data owned by those marketplaces is, in many cases to make money out of it. Google and Facebook to name a few may offer you their services free of charge, but it comes with its own price. The personal data of their customers will be used to generate business revenue by selling ads which are displayed back to their users for example. Facebook–Cambridge Analytica data scandal is an inevitable consequence in the centralized world, where data privacy is abuse [[12](https://www.theguardian.com/us-news/2015/dec/11/senator-ted-cruz-president-campaign-facebook-user-data)]. Furthermore, centralization comes with censorship. Governments like to control and regulate particular types of marketplaces or platforms for political or secure purposes. On the other side, centralized marketplaces or platforms themselves want to choose who is welcome to use their platforms. Regulation and user data usage, generally are not transparent to users and out of their control.

Payment methods in centralized marketplaces or platforms nowadays are still mainly via fiat currencies. Those methods still need a trusted authority which will increase the transaction fees as analyzed well in the Bitcoin whitepaper [[1]((https://bitcoin.org/bitcoin.pdf))].  The centralized marketplaces are trust based business model, which allows the possibility of transaction reversal. By using physical currency otherwise can avoid the costs of dispute mediation and transaction fraud, and yet that cannot be done over a communications channel without a trusted party. More importantly, cross-border fiat currency transactions can be slow, inefficient, and expensive. In addition, dispute resolution mechanism in centralized marketplaces depends on trust and reputation. Trust based business model may impact badly the buyer psychology and seller behavior as disputes happen. Unlike centralization, decentralization is designed and built for adversary business environment, thus, it can provide a better and more advanced dispute resolution mechanism based on its trustless transaction model and smart contracts.

Security is one of the most challenges for online marketplaces, especially centralized ones with the single point of failure problem.  Security breach would lead to data leakage which may severely damage marketplaces, including both owners and customers. The top list of data breaches of the 21st century would help have a closer look at the cost and severity of a data leakage to a marketplace [[13](https://www.csoonline.com/article/2130877/data-breach/the-biggest-data-breaches-of-the-21st-century.html)]. One of the main reasons for attackers to compromise those systems is out-of-dated security method by using traditional user ID and password. For some systems, even password is still encrypted with a simple SHA-1 (Secure Hash Algorithm 1), which would be easy to break with the current computing power [[14](https://www.zdnet.com/article/fixing-a-hole-in-security/)]. With its extreme importance, marketplaces should be deserved a safer and better security mechanism with the significant advances in cryptography technology.

Tracking origin of goods and fighting against fake products are not being put enough efforts not just in reality but also on online marketplaces. On the one hand, it is about the limitation of technology used in those kinds of platforms. There doesn’t exist a mechanism for the current online marketplaces to verify the origin of a listing with multi-laterals. The information of commodity should be confirmed and agreed transparently among multiple parties. On the other hand, it is also about the nature of centralization. Online marketplaces haven’t been investing adequately to solve completely the problem of listing quality. One reason is that they may have to sacrifice the significant number of their merchants because online marketplaces are two-sided business model. That, in turn, would hurt their revenue. Another one is that centralized systems are trust based model. Pushing trust and reputation responsibility to their customers including sellers and buyers could reduce remarkably the operation cost. Unlike their centralized counterparts, decentralized marketplaces would leverage blockchain technology in tracking origin of lisings and preventing mediocre ones, in order to bring more values to their users.

## A Highly Practical Multi-Chain Platform

In this paper, we present Teragrid which is a highly practical and novel blockchain infrastructure based on our throughout research on advantages and disadvantages of the up-to-date blockchain technology and its ecosystem. Teragrid blockchain is built with a mission to revolutionize marketplaces or platforms. We also have a long-term vision on building and enriching Teragrid ecosystem to boost the blockchain value and help contribute to transforming every aspect of society.

### Technological Contributions

Teragrid is a multi-chain infrastructure, which allows running different blockchains with different consensuses depending on particular types of businesses. It offers a very high customizability by permitting users to setup their own network with specific network configurations such as block size and time which impact greatly to the performance and throughput of the network.

Transactions are made cross chains on Teragrid seamlessly, thanks to our “Leagues” and “Cells” concept. We provide an original approach to handle cross-chain transactions by using “Master League” or “Base League”. Tendermint uses Hub-and-Zone concept in its Cosmos network for supporting multiple blockchains and cross-chain transactions [[15](https://cosmos.network/docs/resources/whitepaper.html#the-hub-and-zones)]. Unfortunately, there is a serious flaw in its design, because Hub is considered as a single point of failure which would have a severe disaster to the whole system if it fails. We, however, go beyond than that to question ourselves what would be done better if we could build the network from scratch? As the same question you could ask what would have been done if we could build the Internet with what we have today. The approach is going to be much different. Unlike Hub, BaseLeague has no single point of failure and it makes cross-chain transactions become timeless and effortless. 

Parkhill is a powerful and flexible MVC blockchain framework, which enables a rapid development and deployment of decentralized applications cross industries. Like other MVC application frameworks in high-level programming languages, Parkhill is in charge of building a skeleton of an decentralized application for developers. Hence, they will only have to focus on business logic of their own application, other parts will be transparent to developers and taken care of by the framework Parkhill. What’s more, the heart of programmable blockchains (a.k.a Blockchain 2.0) is smart contracts or digital deals (a.k.a “Dcodes” in Teragrid). Therefore, Parkhill provides a set of handy modules for developing and running Dcodes or decentralized applications in general such as LawMaker, DealMaker, LeagueChain and Parkhill MVC Framework. 
LawMaker is the module which is responsible for creating and setting a consensus protocol for a particular blockchain or league in Teragrid.

DealMaker is the Smart Contract Template Builder, which will help build and deploy a secure D-code effortlessly.
LeageChain is the distributed blockchain storage for managing and storing valuable data such as transactions in one or more leagues or inner blockchains of Teragrid.

Parkhill MVC Framework is a built-in Web and Rest MVC framework for rapid development and deployment of a Web-based decentralized application or REST-based Web APIs. 

In term of blockchain consensus, for now we choose Federated Byzantine Agreement (FBA) [[16](https://www.stellar.org/papers/stellar-consensus-protocol.pdf)] as the default consensus for Teragrid Network, after investigating and examining carefully the available consensus algorithms and corresponding blockchain infrastructures. We also have a plan to support several built-in prevailing consensus algorithms in Teragrid to meet diversified requirements of different businesses.
Last but not least, in order to grow and strengthen Teragrid blockchain infrastructure, we have in our roadmap to build SDK, API and other supporting development tools for Dcodes developers.

### Business Contributions

Two key components in Teragrid ecosystem are TeraCoin and TeraWallet. They will facilitate cross-chain payments and transactions seamlessly. TeraCoin is our built-in cryptocurrency which shares the same characteristics with Bitcoin, Ether and so on. However, to prevent volatility of cryptocurrency, Teragrid introduces a novel solution by separating two different characteristics of cryptocurrency, including stoke and currency. Teracoin will represent as shares and will be traded on the exchanges, which allows its price being fluctuated. Teratoken will represent currency or payment means and will be used internally only in Teragrid services or Dcodes. In addition, Teracoin and Teratoken will be exchangeable back and forth via TeraWallet.
![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/TeracoinvsTeratoken.png)
Figure0. Teracoin vs. Teratoken

TeraWallet will be used by our users in Teragrid Network to manage their cryptocurrencies, tokens, and perform payments and transactions with other TeraWallets in the network in the most convenient way. Furthermore, as we notice the importance of having a secure and private communication among users in the network, Teragrid also develop an in-house messaging application named TeraTalk.

Apart from our core applications, Teragrid has a long-term vision and strategy to partner with other businesses to work closely with them for developing and deploying their decentralized applications on our blockchain infrastructure. We strongly believe that by emphasizing our resources on supporting our partners, who possess great business experiences in their zone, to help them succeed what they are best at , it would eventually value much more to our customers and partners.

# Teragrid Design

## Multi-chain Support and Privacy Protection with Leagues and Cells

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Leagues-and-Cells.png)
Figure1. League and Cell Concept

Multi-chain support is considered as one of the key features of Teragrid Network. Teragrid is a decentralized grid comprised of sovereign parallel leagues. Each league is an independent, private or public blockchain with its own consensus algorithm and network configuration. And each league is a decentralized network of autonomous cells. Cell is an unit of computation in Teragrid. Moreover, cell is instantiated dynamically and it runs on a network node (physical machine) of Teragrid. In other words, cell is a logical or virtual network node, and each physical network node or peer in Teragrid has one or more cells running on it. The first and foremost blockchain of Teragrid is the Base League with  Teragrid default consensus algorithm - Federated Byzantine Agreement (FBA).

Once a cell is spawn, it will belong to the Base league as default. Later on, the cell can join or leave other leagues at will, however it is always a part of the Base. This design allows Teragrid avoiding the single point of failure as mentioned in the section 1. More importantly, by having the Base league, transactions from cell X in league A to cell Y in league B for instance, can go directly as in the same blockchain or league, because both cell X and Y by birth belong to the same Base league. Therefore, transactions in Teragrid can be made cross blockchains smoothly, securely and without a need for a liquid exchange or a trusted third party. As a result, you are able to send or receive token or cryptocurrency of a league to or from other league in Teragrid Network without using a side-chain approach as in other blockchain infrastructures or networks such as Ethereum.

In addition, multi-league or multi-chain in Teragrid improve privacy and enable scalability as well. Each league, which is considered as a self-governing shard (referred to sharding technique in database), conducts its consensus process parallel and independently with others. Therefore, it helps boost the overall system performance and eventually makes Teragrid scalable. 

## Consensus Protocols in Teragrid

Teragrid is a multi-chain network, and each blockchain can set up its own consensus protocol according to its business nature. Thus, Teragrid plans to support several widely-adopted consensus algorithms such as Proof of Stack, Proof of Authority and Byzantine Fault Tolerance (BFT). However, for the first phase we use Federated Byzantine Agreement (FBA) as mentioned in the previous section as our default consensus protocol in Teragrid. FBA belongs to BFT consensus protocol class. The main reason for why we decided to choose FBA as the default consensus protocol in Teragrid is that it is proven for high throughput, low cost and scalability. Even FBA is a semi-trusted, however Teragrid is designed as a hybrid blockchain solution, which allows both private blockchains and public blockchains to coexist in the Grid.

In order to understand more about BFT and FBA, following here is the comparison table of available consensus algorithms and their corresponding blockchains:

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Consensus%20Protocols.png)
Figure 2. Consensus Protocols

## Parkhill Framework

Parkhill Framework is designed to be a powerful and flexible blockchain framework for rapid development and deployment of a decentralized application on Teragrid Network. Parkhill Framework applies best practices of modern software design in its architecture such as modularity and microservices. Both modularity and microservices approach allows Parkhill Framework to be broken down into multiple component services. And each service can be deployed and executed independently without weakening the integrity of the whole system. That means that microservice and modularity architecture gives developers the freedom to independently develop and deploy services. 

In addition, the design also improves fault-tolerance of the system, if one of those services fail, others still continue to work. Since each service is independent and loosely coupled with others, each of them can be implemented by different language, which gives more flexibility to developers. More importantly, scalability, reusability, as well as efficiency are guaranteed in the framework. Parkhill Framework is easy to scale and integrate with third-party services. Components can be spread across multiple nodes without any geographic limitation in the entire Teragrid Network.
   
![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Parkhill%20Framework.png)
Figure 3. Parkhill Framework Overview

Parkhill Framework consists of key blockchain features broken down into modules. These modules are grouped into Core Container, LawMaker, D-LeagueChain, DealMaker and Parkhill MVC Framework as described in the above diagram.

### Core Container

Parkhill Core consists of Consensus Services, Blockchain Services and D-code Services as the following diagram.

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Parkhill%20Core.png)
Figure 4. Parkhill Core Components

Consensus Services provide services for handling consensus work in Teragrid Network. Consensus Manager module is to manage all consensuses being used in the network, since Teragrid is a multi-chain blockchain platform which allows multiple chains or leagues with their own consensus protocol to co-exist. Consensus Protocols module supplies the definitions and settings of all consensus algorithms supported in Teragrid.

Blockchain Services provide fundamental blockchain and storage services for Teragrid Network. These services consist of Membership Manager, Distributed LeagueChain, which are built on top of P2P Protocols and LeageChain Storages. Membership Manager is responsible for managing membership of a cell to a certain league. Once a cell join or leave a league, the participation or membership information will be updated and managed by Membership Manager module. Distributed LeagueChain is an independent blockchain for each league, the chain will be kept locally on each physical node of Teragrid Network. P2P Protocols module is in charge of providing a means for peer-to-peer communication among nodes or cells in the Teragrid Network. LeagueChain Storages module is considered as a distributed low-level database which stores and manages all blockchains created and used in created leagues of the Teragrid Network. LeagueChain Storages will be synchronized across the network to ensure integrity of data stored in blockchains.

D-Code Services offer services related to d-codes or smart contracts. These services contain Secure Sandbox which is built on top of Secure Register. Secure Sandbox is d-codes run-time environment and it is designed for better security. D-codes run in Teragrid are considered as infinite-loop programs. Therefore, being executed in a secure sandbox will guarantee that any crushes or tampered actions will be minimized and thus, that will not impact the other modules or components of the system.  Secure Register plays as role as a secure database to store execution-related data for d-codes besides blockchains.
Last but not least, services in the Parkhill Core will be communicated with each other via events and messages. In order to ensure the processing order and overall performance improvement, message queues or message brokers will be used in the Teragrid system.

### LawMaker: A Consensus Definition Built-in Tool

LawMaker module is built on top of Consensus Services. LawMaker uses consensus-related services provided by its lower-layer block. LawMaker allows network administrators or developers to define, set up and configure an available consensus for a league in Teragrid Network. For first move, mFBA will be used as default consensus in Teragrid, however we also plan to support other well-known consensus protocols such as PoS, PoA,  BFT and so on.  

LawMaker is modular and designed to enable pluggable consensus. Parhill Framework allows changing consensus protocol for a particular league on fly. As a result, deployment and operation of a blockchain in Teragrid will be no cumbersome.

### DealMaker: Dcodes Template Builder

With an aim to make d-codes development more time-efficient and secure, we even go one step beyond what Ethereum offers Solidity programming language for building smart contracts. DealMaker is introduced in Parkhill Framework as a d-codes template builder which is a flow-based programming tool for building, running and testing or valuating a d-code or smart contract. 

Smart contract is fundamentally a state machine or transition machine with contractual conditions. Inspired by JSON-based states machines, we propose an out-of-box solution to DealMaker: a JSON-based declarative language for developing a d-code in Teragrid. JSON is used widely in most of popular software platforms and it is also supported by most of programming languages. Moreover, JSON is seen as web or network data file format due to its advantages such as human-readable and easy-to-parse. Parallel with JSON-based language, DealMaker also provides a flow-based programming language which is the highest level language to design and run a d-code. A GUI-powered development environment will be offered to allow developers doing drop-and-drop stuff to build a d-code, which as a result will enable the rapid development and deployment of a d-code or smart contract. 

### D-LeagueChain

D-LeagueChain is built on top of Blockchain Services. It provides a higher-level APIs of Blockchain Services to other modules such as Parkhill MVC Framework. D-LeagueChain stores transactions taking place in a particular league or cross-leagues (through the Base league) in Teragrid Network.

### Parkhill MVC Framework

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Parkhill%20MVC%20Framework.png)
Figure 5. Parkhill MVC Framework (WEB and REST)

Like MVC Frameworks in high-level programming languages for web application development, Parkhill MVC Framework plays a key role to enable rapid development and deployment of a decentralized application in Teragrid.  However, nowadays web applications are not dominant as they did in the past. Instead, mobile applications became more popular than ever before because the advent of smartphones and mobile devices and also they have become more and more powerful. In addition, REST is widely adopted for software services and microservices-driven systems. As the matter of fact, building REST-based Web APIs should be treated equally as building web applications. For that reason, we have an innovative solution to tackle the d-apps development challenge by providing both Web and REST-based Web APIs in Parkhill MVC Framework.

Parkhill MVC Framework consists of three main modules View, Model and URL Dispatcher. View supports developers to build Web UI and Web APIs, thus Parkhill MVC Framework provides built-in Web Templates and Serializers respectively. Built-in Web Templates like in other MVC Frameworks allows developing Web UI rapidly with built-in tags embedded in HTML tags. Serializers are responsible for serializing data objects in Model to JSON-based data to transfer via network environment. URL Dispatcher consider as Controller does mapping of requested urls  to the right views in View layer. Model contains two separate modules: Business Logic and Chain Access Logic. Chain Access Logic is in charge of mapping data in League Chain Storage as database to data objects in Models. Meanwhile, Business Logic describes the sequence of operations associated with data objects to carry out the business rules or tasks.

### Payment Gateway

Without limitation to transactions in Teragrid-powered tokens or cryptocurrencies, we plan to build and integrate a payment gateway in Teragrid Network to support a wide range of tokens or cryptocurrencies from other blockchain platforms such as Bitcoin and Ethereum. We may have a strategic partner with some of decentralized exchange platforms such as Kyber Network to realize our vision. 

By having a payment gateway, transactions in Teragrid will be conducted in without any restrictions to any kinds of tokens or cryptocurrencies. That, in turn, would help reduce significantly transaction and exchange fee, as well as the payment convenience that our users would experience during their engagement in Teragrid Network.

## Teragrid Components and APIs

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Workflow.png)
Figure 6. Read and Write Flow of Teragrid

Teragrid Components on each network node consist of D-App (short for a Decentralized Application) and Teragrid Network. D-App communicates with Teragrid Network via an application blockchain interface named Asura. Asura is a middleware to convey the request and response messages between D-App and Teragrid Network. Apart from Parkhill Framework which contains key components of Teragrid, Coordinator module ensures that any updates to a blockchain or a leaguechain on one cell will be first verified and then broadcasted to other cells in a certain league or cross-leagues via the Base league to reach a consensus. After achieving an agreement among members or cells of the league, the updates will be written irreversibly to the corresponding leaguechain.

Teragrid APIs: There are two main kinds of requests or messages in Teragrid Network, including WriteRequest (W-REQ) and ReadRequest (R-REQ). 
* The workflow of a R-REQ from a d-app to TeraGrid Network is quite straightforward and synchronized. First, a R-REQ will be sent from a d-app to the Application Blockchain Interface - Asura. Subsequently, the message will be forwarded to a corresponding d-code which acts like a software service waiting for requests to process. Since it is a query to a leaguechain, then the d-code will read data from the right leaguechain via a predefined API-based query. D-code will return the query result as a ReadResponse (R-RES) back to the d-app via Asura. Finally, The d-app will process the R-RES to update the application state. 

* Unlike R-REQ, the workflow of a W-REQ needs more steps and is an asynchronized process. Like R-REQ, a W-REQ will be sent from a d-app to Asura interface. After that, Asura will forward it to a right d-code to process. Here d-code will check the request type and pass it to Coordinator module rather than to the corresponding leaguechain. Coordinator will broadcast the message along with other messages in a block to other cells in the matching league or cross-leagues via the Base league. Once the request is validated and agreed by cell validators, it will be written irreversibly to the right leaguechain by the d-code. The request result then will be sent back to the d-app as a WriteResponse (W-RES) via Asura interface. Last but not least, the d-app will process the W-RES to update the application state.  

## Market Research and Analysis

Following here are comparisons of Teragrid Blockchain Network to the well-known Blockchain infrastructures in term of architecture, characteristics and functionality.

### Comparison​ ​To​ The ​Existing​ Blockchain Infrastructures

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Architecture.png)
Figure 7. Blockchain Infrastructures

### Comparison​ ​To​ The ​Existing​ Blockchain Characteristics

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Infrastructures.png)
Figure 8. Blockchain Characteristics


### Comparison​ ​To​ ​The Existing​ Blockchain Functionality

![block_picture.jpg](https://github.com/teragrid/teradocs/blob/master/resources/Functionality.png)
Figure 9. Blockchain Functionality


# Teragrid Business Ecosystem

Building and developing Teragrid ecosystem are our ultimate goals to increase the value of Teragrid Blockchain Network. Besides developing core applications of the blockchain infrastructure such as TeraCoin, TeraWallet and TeraTalk, we also have in mind to build the earliest business adopters who are likely to have a high potential for a business growth, including a decentralized real estates platform, a decentralized crowdfunding platform and last but not least a blockchain-based insurance platform. 
	
## TeraCoin: Teragrid Cryptocurrency
## TeraWallet: Teragrid Wallet 
## TeraTalk: A Secure Message Platform Integrated in Teragrid
## TeraReal: A Decentralized Real Estate Platform
## TeraFund: A Decentralized Crowdfunding Platform
## TeraInsure:  A Blockchain-based Insurance Platform

# Limitation and Conclusion

One of the limitations that Teragrid Network has is that it is a permissioned blockchain infrastructure with using semi-trusted consensus protocol FBA as default. One of the reasons that we have designed Teragrid Network as a permissioned one is that we put scalability, security and privacy as the highest priority rather than public and full decentralization. Another reason is that with the limitation of current blockchain technology including consensus protocols causes a fully-decentralized blockchain impractical or infeasible due to storage, throughput and scalability problem as seen in Bitcoin, Ethereum and other public blockchains.
 
To address the limitations of the current blockchain technology, we have defined a set of criteria for our own blockchain infrastructure. In more details, Teragrid Network provides rational solutions to achieve low cost, high scalability and customizability with modularity approach, firm security and privacy protection with multi-league concept, high deployability and adoptability with a built-in Parkhill MVC Framework. All in all, Teragrid Network is designed and built to be a highly practical blockchain platform. 