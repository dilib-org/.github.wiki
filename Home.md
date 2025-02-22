# How to fork the Internet Archive

See [What does it mean to fork the archive](#what-does-it-mean-to-fork-the-archive), for the high-level, basic description of "forking".

If you're interested in only making improvements to the website/front-end, and serve the same content already available at an existing fork, it's simple:

  1. Register a Domain Name for your archive (or use a subdomain of a TLD you already own).
  2. Deploy the [website](https://github.com/Archivium/website)
    * Part of this deployment will be to select which upstream archive to mirror (archive.org, archive.ohmi.org or some other existing fork)

If you're interested in modifying the content served to patrons, either by adding, deleting, or changing the items served by another fork or archive.org, you will need to fork not only the website, but also create a storage network, an implement your modification strategy in some way:

  1. Deploy a server that will serve your modified index. If your fork is small, like a personal fork or a company fork, this server can "serve the index" by answering to search queries itself.
  2. If you're serving enough patrons to require load-balancing, you'll need to deploy or recruit Delegated Delivery Authorities to share the load of serving the index, and deploy or recruit Participating Storage Nodes.
  3. Your PSN's need to store your modifications compared to the upstream fork (ie, just the diff's). Data that you serve unchanged can be served from your upstream's DDNs. The more data you modify, the storage larger load you'll need to accommodate. You can scale horizontally by adding more PSNs

When you serve a fork with modifications, you'll need to somehow make those modifications. Eg, if you will be redacting content, you might need reviewers, editors and publishers to do the work according to your policies. If you'll be providing an improved archive by implementing a more capable search algorithm, then you'll need compute to calculate your better indexes and publish them. If you'll be providing additional content, like LLM-generated summaries, then you will fork the upstream's items and add edit the respective item contents, possibly in a completely automated way, then serve your improved items.

If your fork is for public use, ie, you need volunteers to join your cause, you'll need to promote your fork, convince volunteers to run the Delivery Node and the Storage Node software and configure their installs to mirror your domain name. The amount of modification you make to the upstream will correlate with the number of volunteers you need to store your modifications. Eg, if you do 1TB worth of modifications, you'll need at least 1TB worth of volunteer pledges for your archive.

If your fork is for private use (such as your household, your company or your country), you'll likely have to provide the infrastructure needed to serve your fork (ie, pay for it and maintain it yourself).

Forking an archive is a almost [zero-sum game](#forking-is-a-zero-sum-game), which makes forking easy. However, something very important is gained: for each fork, there is an additional, hopefully independent head of liability. If the original Head of Liability (eg, the Internet Archive organization) is somehow successfully attacked, either through courts, DDOS, (lack of) funding, or even human error, its content might disappear, but the same content would remain available from a less vulnerable Head of Liability (another organization). Making forking "easy" means there can be many Heads of Liability, and thus many domains serving the same content, making it that much harder to destroy the humankind's preserved knowledged.

**The more we fork it, the more fireproof this modern Library of Alexandria becomes.**


## Glossary

DDA:
Delegated Delivery Authority - a compute node run by a volunteer that serves index data to patrons and to Participating Storage Nodes (PSN). Typically a VPS running close to the Internet backbone. Its DNS authority is delegated by the Head of Liability.

DDN:
Delegated Delivery Node - a node with the same function as a DDA, and acts as a DDA mirror, except its delegation comes from the DDA, not from a HOL.

PSN:
Participating Storage Node - a storage node run by a volunteer who donates disk space to the fork. It is a content addressable database, and will return the block of data addressed by the hash (SHA1) of its content. Its content is coordinated by one or more Delegated Delivery Authority's (DDA).

Head of Liability (HOL):
The person or organization who decides to create and run a fork/copy of the Internet Archive. They are responsible for the policy of what information is included or excluded from their archive (Eg, DMCA claims go to this entity). This entity tracks the reputation of DDA's and PSN's and delegates via DNS, the authority to manage index data to trust-worthy volunteers. (Eg, the index partition served at b345678.index.my-archive-fork.org is delegated by the HOL as a nameserver delegation to some volunteer, who can then delegate further, to DDN)

Index Partition:
A subset of all index data that can be delegated to an individual DDA. Eg. items starting with A-P could be one partition, and R-Z a second partition.

Index Shard:
A copy of an Index Partition that is replicated by multiple DDNs for load-balancing.

## Architectural Topology

In a forked archive, the Head of Liability (you) decides what will be included in the archive. You have full control over every single block of data preserved under your domain name. You exercise that control by delegating authority to volunteer Delegated Delivery Authorities (or withdraw their delegation if their performance/reputation fails to meet your standards). You feed the index to your DDAs, who have the responsibility to serve it to archive patrons and also to coordinate Participating Storage Nodes.

DDAs can and do, further partition the partitions they are responsible for to DDN's, who themselves can (a) further partition and delegate or, (b) maintain a storage swarm. Both DDAs and DDN's decide whether to sub-partition or to maintain storage depending on the size of the archive, and availability of storage. 

Small example: if the entire archive preserves 100GB of data (ie, a tiny archive), DDAs may decide to maintain a storage swarm which might be made up of 2-3 storage nodes.

Large example: a large archive, 5EB of data in 10B items (ie, 500TB index), served by 100M Participating Storage Nodes will break up the index into sub-delegations in a divide-and-conquer way such that each storage swarm might contain about 1000 PSN's, and each delegated DNS zone is no larger than 2000 subdomains, and each DDN is delegated a sub-index sized according to their resources. If a typical DDN pledges 10Mbps and 20GB of index storage, this might mean if can serve the traffic generated by 20k patrons, and must serve 20GB/50TB, or a small fraction of the full index, which might correspond to a 19-bit prefix. This network would have 262k DDN's, organized in about 131 delegated zones. The TLD (you) your have 131 delegations in your zone, to 131 DDAs (about 8-bit prefix, or xx.index.example.org, or a 2 "x" character subdomain), and each of them would have 2000 DDN delegations in their zones (ie, about 11-bit, yyy.xx.example.org, a 3 "y" character subdomain).

All the figures above are network parameters that are determined by the network itself, in response to conditions like the size of the index, the load by patrons, the number of storage nodes available, the average storage pledged by the storage nodes, etc. This way the network is able to optimally configure itself, dynamically adapting to the workload.

The diagram below demonstrates a two-level delegation, and and a simplified prefix based on the first letter of the item identifier. This example divides the full index into two halves at the HOL level (items starting with "A-P" and "R-Z" respectively), and each DDA further sub-delegates their delegation to several DDNs into ranges covering only two letter prefixes ("A-B", "C-D", etc). Subdomain names like "A-P" are used only for clarity and simplification. A deployed network will encode an n-bit prefix of the hash of the item number. Eg. a fictional item with identifier "example-item", with a SHA1 hash 814d7247106b8e2172d806d8d076cc0460503f10, would be allocated to a DDN at subdomain 4d7.81.index.example.org, or the base-32 representations (ie, 8-bit and 11-bit prefixes respectively).

```mermaid
graph TD
    HOL["Head of Liability (you)"] -->|Delegates Index Partition 'A-P'| DDA1[Delegated Delivery Authority 1]
    HOL -->|Delegates Index Partition 'R-Z'| DDA2
    style HOL fill:#b7e4c7,stroke:#40916c,stroke-width:2px,rx:10px,ry:10px
    
    DDA1 -->|Delegates A-B to dozen DDNs| DDN1[Delegated Delivery Node 1 - A-B.A-P.index.example.org]
    DDA1 -->|Delegates C-D, etc | DDN2[DDN2 - C-D.A-P.index.example.org]
    
    DDA2 -->|Delegates R-S| DDN3[DDN3 - R-S.R-Z.index.example.org]
    DDA2 -->|Delegates T-U, etc| DDN4[DDN4 - T-U.R-Z.index.example.org]
    
    DDN1 -->|Coordinates/tracks Storage| PSN1[Participating Storage Node 1]

    DDN2 -->|Coordinates| PSN3

    DDN3 -->|Coordinates| PSN5

    DDN4 -->|Coordinates| PSN6

    subgraph HOL_Delegation
        DDA1
        DDA2
    end

    subgraph DDA1_Delegation
        DDN1
        DDN2
    end

    subgraph DDA2_Delegation
        DDN3
        DDN4
    end
    
    subgraph S1[DDN1's, A-B Storage Swarm]
        PSN1[PSN x100's]
    end

    subgraph S2[DDN2's, C-D Storage Swarm]
        PSN3[PSN x100's]
    end

    subgraph S3[DDN3's, P-R Storage Swarm]
        PSN5[PSN x100's]
    end

    subgraph S4[DDN4's, S-T Storage Swarm]
        PSN6[PSN x100's]
    end
    style S1 fill:#a3d5f7,stroke:#4c9fd4,stroke-width:2px,rx:10px,ry:10px
    style S2 fill:#a3d5f7,stroke:#4c9fd4,stroke-width:2px,rx:10px,ry:10px
    style S3 fill:#a3d5f7,stroke:#4c9fd4,stroke-width:2px,rx:10px,ry:10px
    style S4 fill:#a3d5f7,stroke:#4c9fd4,stroke-width:2px,rx:10px,ry:10px
```

DDNs coordinate storage nodes by acting in a similar way to how a torrent tracker coordinates a torrent swarm.

## Participating Storage Node logic

Participating Storage Nodes choose cooperatively what data blocks to store. They use bittorrent-like messaging among themselves, but with some significant modifications:

  * The DDN's communicate to the PSN's the amount of redundancy required for each individual data block. Popular blocks will be assigned a higher redundancy requirement. Since PSN's are ultimately serving the data, this balances the load from patrons for popular content in the archive, while not wasting storage on unpopular blocks.

  * Some PSN's may operate as 'sentries' rather than storage. They will store Reed-Solomon erasure code data for the swarm's data pool, which is never served to patrons or other nodes, but can be used to recover blocks when they disappear from the network, eg, when a PSN goes offline, taking with it the only remaining copy of a particular block. Volunteers who are rarely online, or are behind NAT's can fit the role of network healers. They can't reliably serve the data, but they can repair missing blocks when needed - they act as the parity store and reconstruction logic of classical RAID.

A storage swarm might have hundreds of nodes, and typically provides a larger aggregate storage pool than the amount of information allocated to it by the DDNs.

For example, a swarm might have a combined storage pool of 10TB, made up of 100 PSN's each contributing 100GB of disk space. DDN's would allocate anywhere from 1 to 7TB of item data, in the sense of an archived "item", to this swarm. This "load factor" is a network parameter, determined by the delegated authorities. Most of the blocks in an item are typically "unpopular", and only need to be stored with a low redundancy around 1.0, while "hot" blocks, will be mirrored by tens of PSNs, or possibly even on every PSN (thumbnails and metadata blocks are typically "hot" because they are accessed much more often than the item's contents). Overall, the "margin" between the 10TB of aggregate disk space and the 1-7TB of archived data is used to provide extra redundancy for the "hot" blocks. Effectively, this might mean the 10TB swarm combines 1-7TB of "cold-storage", combined with 9-3TB of "online-storage".

Thanks to the redundancy margin allowed by the network, PSN's can choose to pledge anywhere from minimal bandwidth for serving block, to lots. They do this by electing to store mostly unpopular blocks, or mostly hot blocks, or any split in between. A volunteer PSN operator typically configures an amount of storage pledged, eg, 100GB, and an amount of bandwidth eg, 50GB/month. The PSN software will choose which blocks to mirror, and which to advertise as available such that it meets the configure constraints. It could store and advertise only cold blocks, leaving other PSNs in the swarm store and serve hot blocks. PSN's automatically dial down or up their involvement in the swarm to meet the operator's pledge.


# What does it mean to fork the archive?

In simple terms, _forking_ means taking an existing project—like a book, software, or any creative work—and making your own version of it, separate from the original. You start with the original as a base, but then you change or develop it in your own direction.

If you _forked_ a book, it would mean you took the original book’s content and started writing a new version based on it. You might change the storyline, add new characters, rewrite chapters, or take it in a completely different direction. It’s similar to how fan fiction works, but a fork is usually intended to stand as its own separate work.

In other words, forking creates a new perspective of the same work. The new perspective need not be different to the original. The main benefit of forking is that it makes a work available from more than the original supplier.

To fork the Internet Archive means to create a derivative which need not be different, but it allows the content stored in the Archive to be available from additional suppliers. The original supplier of the Internet Archive is Mr. Brewster Khale, who had the brilliant idea of collecting publications into a digital library back in the 1990's.

To fork the Internet Archive means to make Brewster's collection available through other outlets.

The main benefit of forking is to make the work resilient to attack. The Internet Archive is under constant attack from various sources, from government censors to hackers and can even fall victim to human error by the Archive's own employees. A fork of the Archive would mean these risks would be mitigated. With two ways to access the same collection, both ways would have to be successfully attacked in order to practically destroy the collection.

In tech, forking usually refers to accessing a program's source code through another account than the original, and developers can then make changes to their own fork without affecting the original work. Both the original source code and the new version can be accessed. If the original source code is deleted, the fork remains available, impervious of the deletion.

Forking is similar to copying, except for one major difference: while copying a work requires enough blank disk space to hold a complete copy, a forked work does not require additional storage. The same original storage is presented as both the original and the fork. The amount of space required to store both forks is equal to the original content, plus the modifications.

The Internet Archive amounts as of this writing to about 100 petabytes of original information (stored in duplicate on 200 petabytes worth of hard-drives). Forking, without modifications, would mean the same 100 petabytes of information could be accessed through two separate websites. The Archive could, in theory, be forked many times, even by every person, without requiring more storage.

However, the idea behind this project is to make the Archive **distributed** and also **forkable**. Simply making the existing Internet Archive hard drives accessible through several domains would not mitigate the risk of fire, for example. Destroying the building housing the hard-drives would destroy all forks simultaneously. The **distributed** goal is to copy the contents of the Archive and distributing them across many buildings, to mitigate the "all eggs in one basket" problem.

The software that manages the distribution will also be capable of the **forking** function. Part of the **distribution** goal is to put the storage under the administrative control of multiple, independent entities. Ideally, every netizen would control a sliver of storage. The distribution software will track all the disparate units of storage, and assemble any requested book or item from chunks spread far and wide. Data integrity protocols will ensure that malicious netizens cannot tamper with the data they store. The important effect of distribution is that to erase the information, one would have to get multiple or most netizens to collaborate in the destruction. This ought to be hard to accomplish if they are independent.

The distributed data set becomes the collection or "works". Forking it means that the same data stored individual netizens' hard-drives remains in place, but can be accessed through either the original domain name or through the forked domain names. To store their modifications, the fork owners would have to persuade the same netizens to support their fork, by agreeing to store modifications along with the original content on their drives. This "agreement" is as simple as adding the fork domain name to their software configuration.

A netizen who choses to support the distributed Internet Archive and/or its forks would simply list all the domains they support in their software configuration. 


# Forking is a zero-sum game

What makes forking "easy" is that you only need to somehow pay to serve your modifications. Unmodified content can be served directly by your upstream's volunteers. Also, both Delivery Authority software and Storage Node software is able to serve multiple forks simultaneously. If the content if exactly the same, there is no additional load on them from taking on more forks.

Why is forking a zero-sum game? Consider the case of archive.ohmi.org forking the content of archive.org, without any editorial modifications. Patrons of archive.org can choose to access the stored data either through the archive.org website or the archive.ohmi.org website. Some of the traffic that would have gone to one website now goes to another, but the total demand by patrons is the same. In fact, a fork helps its upstream by taking up some of its bandwidth burden. The users decide which website they prefer based on website features or presentation, not the content, which would be identical.

