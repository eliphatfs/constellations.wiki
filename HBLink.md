HBLink is a newly built fast Internet infrastructure stack based on [ESNet](https://my.es.net/map/geographic).
Usually you can get a faster connection via HBLink, through the following endpoints, than connecting to the original endpoints:

+ Aries file explorer https://hblink-aries-dav.nrp-nautilus.io/ariesdv0/
+ Taurus S3 https://hblink-taurus-s3.nrp-nautilus.io (Note: this endpoint does not need to specify ca-cert as `weka.crt`)

TLDR for HBLink: For direct connect endpoints, you go through the public Internet. For HBLink, you go through the public Internet towards the nearest site of ESNet. Then the traffic goes through the high-performance ESNet fabric towards the nearest site to the target (for aries and taurus that would be New York [NYSERNet](https://www.nysernet.org/)), then goes through public Internet again. Minimizing relying on the unreliable, crowded commodity infrastructure speeds things up a lot.