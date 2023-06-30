## Welcome

Welcome to the usenet FAQ!  We have compiled the most frequently asked questions about usenet and organized them here for the community to reference.  We are still working on this section, so please consider this a public preview!

---

## About Usenet

***The most basic concepts of what usenet is.***

### What is Usenet?

**tl;dr:** The internet before the internet existed.

Usenet is a worldwide distributed Internet discussion system. It was developed from the general purpose UUCP architecture of the same name.

Duke University graduate students Tom Truscott and Jim Ellis conceived the idea in 1979 and it was established in 1980.[1] Users read and post messages (called articles or posts, and collectively termed news) to one or more categories, known as newsgroups. Usenet resembles a bulletin board system (BBS) in many respects, and is the precursor to the various Internet forums that are widely used today. Usenet can be superficially regarded as a hybrid between email and web forums. Discussions are threaded, with modern news reader software, as with web forums and BBSes, though posts are stored on the server sequentially.

One notable difference between a BBS or web forum and Usenet is the absence of a central server and dedicated administrator. Usenet is distributed among a large, constantly changing conglomeration of servers that store and forward messages to one another in so-called news feeds. Individual users may read messages from and post messages to a local server operated by a commercial usenet provider, their Internet service provider, university, or employer.

[See Wikipedia for more information.](http://en.wikipedia.org/wiki/Usenet)

### How is usenet different than torrents?

With torrents, a file is downloaded from multiple sources. The speed of a download is variable and highly dependent on the number of people sharing a file. With usenet, you are downloading a file directly from a server. The speed of your download, assuming a good provider, will almost certainly be the maximum your ISP allows.

Another point to mention is that with torrents, access to certain files can be limited to the websites you belong to. 
With usenet, when a file gets uploaded to a group, every website indexing that group has access to the same file. Whether a particular file gets posted or not, and whether certain obfuscation can be read, is up to the automation process of the indexer.

---

## Providers

***Information about usenet providers and what they offer.***

### What is a provider?

In order to get access to files on usenet one must use a provider to download those files. Providers are servers that store the content on usenet, and allow one to download said content. When a file gets uploaded to a particular provider, other providers will download that file from the server it was uploaded to. Theoretically, all providers should have the same content because of this, however in practice there are differences.

Sometimes files may not propagate correctly so a particular file may be broken on one provider but not another. Providers may also limit the amount of time they store a file after it is uploaded to their servers. Providers may also limit the bandwidth to their servers, or have different connection limits.

### What are headers?

Usenet headers contain summary information about the associated Usenet message. Much like the Subject line in an e-mail message, the header typically provides a brief description of the content of the associated message or post. Usenet headers can contain basic information such as who the message is From, the Newsgroups the message should post to, and the Subject of the message. However, a header may also contain detailed information that can be used by reader software to reconstruct complex, multi-part messages.

### What is the difference between a block account and an unlimited account.

To use usenet a news provider usually sells access to the files stored on their servers. Depending on the particular plan your purchase an unlimited number of files can be downloaded from their servers, or you could be limited to only downloading up to a certain amount of files (which is called a block account). So for a block account, if you purchase 100GB, you can download a total of 100GB of files before you have to purchase another block.

### Why should I have a block account on top of my unlimited account?

Because of errors in file propagation among usenet providers, DMCA take downs (accidentally on linux distributions), and possibly lower retention on your main provider over your block account, content could fail on one provider, but be accessible on another. When purchasing a block account make sure the provider you are using is on a different tier 1 provider. Examples of tier 1 providers are giganews/supernews and HW Media. Many tier 1 providers resell to other companies. For example, newsdemon resells HW Media and Usenet.net resells giganews. Having an alternate provider, on another backbone, will sometimes solve a "missing articles" error. 

### What providers do not take down DMCA content?  Are there any that don’t?

All providers and indexers are, or can be affected by DMCA (or equivalent) requests.

### Do Usenet Service Providers keep Activity Logs?

This is an important question that you should ask each usenet provider.  Check with your provider to make sure you stay safe.

---

## Indexers

***Information about what indexers are and how they work.***

### What is an indexer?

An indexer is a piece of software (usually hosted as a website) that download headers from usenet.  It automatically builds releases and indexes them like google indexes the internet.

### What is NewzNab?

NewzNab is a usenet indexing application written in php, that makes building a usenet community easy.

### What is an NZB file?

NZB files are the most common tool used to download files from usenet. NZB files were invented to simplify the process of downloading multi-part files. Because usenet was designed to download smaller packets of data, most files you will download are actually broken into many smaller blocks of data. An NZB file helps your usenet client locate and download those specific file parts from your usenet provider.

### How do I get invites to private indexers?

There are a few ways that you can join a private tracker. One method is by asking for an invite in /r/usenetinvites. Redditors periodically share invitations to these sites. Another way is by following blogs and forums that discuss usenet. Finally, participating in the usenet community (whether it be on Reddit, IRC, or another forum) will help increase your chance of getting invited to a private indexer.

### Should I pay for VIP indexers?

Most indexers offer premium features if you are willing to pay.  It is entirely up to you if those features are worth the money.  Please consider that running an indexing site can be costly.  It is usually a good idea to support sites that you frequently use.

Jump to [list of known Indexers](https://www.reddit.com/r/usenet/wiki/indexers)

---

## Software and Downloading

***Information about different ways to access and use usenet.***

### What tools do I use to download from usenet?

After purchasing access to a news provider and downloading the nzb of a particular release from an indexer, a news reader can be used to open the nzb and start the download of the file from your provider. Commonly used news readers are [SABnzbd](http://sabnzbd.org/) and [NZBGet](http://nzbget.net).

### Why are things not completing?  What is a broken download?

There are many reasons why a download could fail. It can be errors in propagation of content from one news host to another, DMCA takedown notices to a provider, or your news provider does not have a file in their retention because of it being greater than x days old. Many times these problems can be alleviated by buying block accounts from other tier 1 providers or their resellers.

### Can you automate all of this stuff?

Automation is indeed possible with usenet. An example is using [SABnzbd](http://sabnzbd.org/) or [NZBGet](http://nzbget.net) and good indexers in conjunction with a program that can download past content, or schedule the download of future content. [Sonarr](http://www.sonarr.tv/) or [SickBeard](http://sickbeard.com/) is commonly used for TV, [CouchPotato](https://couchpota.to/) for movies, and [Headphones](https://github.com/rembo10/headphones) for music. [FlexGet](http://flexget.com/) has support for both movies and TV and can be used for other types as well, but is currently lacking mature web user interface coming mostly from configuration file and service integration background.

### I have heard about this “Holy Trinity”.  What is it?

The "Holy Trinity" of Usenet are three programs: A movie NZB downloader (Radarr or CouchPotato), a TV NZB downloader (usually Sickbeard or Sonarr), and an NZB Usenet client (usually NZBGet or Sabnzbd). The downloaders will automatically search your usenet indexer for movies or TV series you are interested in, and send those NZB files to your Usenet client, which will then download the media from your Usenet provider.

### What is a PAR and RAR?

A .rar file is a file which has been compressed to a smaller size. Files downloaded from the internet are often compressed to decrease the time needed to download the file, as well as decrease the cost to the entity hosting the file.
A par file is designed to check for, and attempt to repair damage to a file.

### How do I repair a release?

Many newsreaders (such as [SABnzbd](http://sabnzbd.org/) and [NZBGet](http://nzbget.net)) will automatically repair or attempt to repair broken files using par files after download. If not through your newsreader, a program such as [quickpar](http://www.quickpar.org.uk/) can be used to do it as well.

---

## Staying Safe

***How to stay safe***

### Is Usenet safe?

Usenet can be fairly dangerous for those not paying attention. It is very common for viruses and malware to be packaged with releases. Using a reputable indexer, reading comments on releases, ensuring appropriate file sizes and names with pre databases, and scanning downloaded files with a good AV are good ways to stay safe on usenet.

### Should I use a VPN provider with usenet?

Using a VPN account with usenet is beneficial, but not required. There are two major points at which your IP address could be logged and stored while downloading a file. First, when you obtain the .nzb from an indexer, and second, when you are actually downloading from your provider. Although with https your ISP will not see what you are downloading, anyone with access to the logs of the indexer or provider could see what you have downloaded or planned to download. With a (reputable) VPN, those points of identification would be rendered neutral as they would obtain the IP of your VPN server instead of yours.

### Should I connect through SSL?

Some Usenet providers allow users to connect through SSL, or Secure Sockets Layer. By enabling SSL your Usenet traffic will be encrypted. This means that your ISP, or any other person looking at your traffic, will be unable to see the specific content that you are downloading. In general, it is recommended that users enable SSL as it has no noticeable impact on transmission speeds. Using SSL also can help prevent bandwidth shaping from network administrators. Finally, SSL gives users a greater degree of legal protection from accidental copyright infringement.

### Look for providers that don't keep logs.

It is important to look for a provider that does not keep any logs of information that you download.  Look on the providers website to make sure there is a statement about log activity.  Choose a provider that does not keep any.

---

## Other Stuff

***Other information related to usenet.***

### What is PreDB?

A pre database compiles the names, sizes, and other pertinent information about files which have been released under official scene standards by a scene group. Scene releases are generally considered of higher quality because of a strict adherence to certain guidelines designed to ensure quality and compatibility.