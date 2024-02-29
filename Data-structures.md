# Context
The projects are listed in a file of tab-separated-values (tsv). 

## File structure

The columns are:
1. project code
1. public page
1. code repository

## Important details for projects with several code repos
Where the project has more than one code repository, each additional repository is a separate row in the file. It is treated as being in the first column as there are no tabs preceding it on the line. Here's an extract which provides several examples of projects with one code repo and several with 2 or more code repos.

## Extract of the file contents to illustrate
```
2017-10-006a	https://nlnet.nl/project/vita	https://github.com/inters/vita/
2017-10-011	https://nlnet.nl/project/secushare-box	https://git.sr.ht/~dvn/boxen
https://git.sr.ht/~dvn/toast
2019-02-021	https://nlnet.nl/project/CoinDiscovery	https://github.com/Ayms/bitcoin-wallets
https://github.com/Ayms/bitcoin-transactions
https://peersm.com/wallet
https://github.com/Ayms/bitcoin-transactions
2019-02-022	https://nlnet.nl/project/GNS	https://git.gnunet.org/
https://github.com/GNS3/gns3-gui
2019-02-037	https://nlnet.nl/project/fediverse_space	https://gitlab.com/fediverse.space/fediverse.space
2019-02-041	https://nlnet.nl/project/StreetComplete	https://github.com/westnordost/StreetComplete/
```