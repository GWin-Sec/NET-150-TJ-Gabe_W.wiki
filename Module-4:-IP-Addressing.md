### IP Address
* 32 bit number, or 32 1s and 0s
* Typically displayed as four 8 bit numbers
>* called dotted decimal notation
>* Each 8-bit number is called an octet
* Highest value in an octet is 255
* Includes BOTH HOST AND NETWORK ID
* Net ID is always at the **beginning of address**, length varies from 8-30 bits. **Host ID is what remains**
* Subnet Mask tells how many bits are in the net ID (e.g. /24 means first 24 bits are Net ID)
* 129.170.0.0/16 means addresses can be assigned from 129.170.0.1 through 129.170.255.254
* You get less assignable IP addresses the higher your subnet mask number is

### Subnet Mask
* The subnet mask uses 1 and 0 bits to indicate that the
* corresponding bit of the IP address is either the:
>* network (1) or
>* the host (0) portion.