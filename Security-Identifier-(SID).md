Security Identifier: How the computer sees users, not by the username but by a number.

Domains allow you to set rules for multiple devices

Types of computers in domains:

Domain Controller(DC): Contains the Active directory. In charge of everything in the domain and holds all the information such as settings, policies, and usernames and IDs. The version of the domain is based off the domain controller. The devices in the domain can be any version.

Member Servers:

Client Computers: The devices used by the people in the domain

Parts of a SID S-1-5-21-140789816-1097400475-1238779560-113417

S = SID

1 = Revision Level

5 = Identifier Authority Value

21-140789816-1097400475-1238779560 = Domain or local computer identifier

113417 = Relative ID

The SIDs with relative IDs below 1000 general belong to the system ex: admin is 500

SAM = Security Account Manager. On every windows machine, stored in registry.