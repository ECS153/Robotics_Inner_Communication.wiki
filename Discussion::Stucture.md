# Structure
### which style
- [x] Like HTTP over TCP / SSL over TCP <= pass in function object for Tx/Rx
- [ ] Just generate text for lower level, still manually use lower level interfaces for Tx/Rx
#### Why
* Easier interface
* More friendly for implementing FSM, etc

## Connection oriented?
Yes but not need as complicateed as TCP

~Congestion control~, ~Flow control~, ~Packet Loss~
#### Why no packet loss handling
* Unlikely -> UART direct connection
* Even there is, does not matter <- high frqeuent
#### Why must connection oriented
* ~distinguish~ **Ad-Hoc**
* No need? <= ad hoc model no multiplexing
* ~Overhead?~ => minor, unlikely for unexpected connection shut down
* Unless H/W failure <- Impossible for S/W solution
* !! Negotiation => exchange secret keys
* ~3-way handshake?~
* ~handwave~ just power off => all cache flushed √
* connection establish: negotiation for secret channel

## De/En code algorith
**Find some online lib**
@Leo: ? (Crypto++)[https://www.cryptopp.com/]
@Eric researching
## Negotiation & Exchange keys
**_TODO_**
#### Basic idea
1. asy for key exchange
1. W/ key => sym encrypt
1. byte level

# UML
*__TODO__*