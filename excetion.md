# Exceptions
### Necessity
robust

BUT: 
* ~not adaptive for certain compilers?~
* Overhead
  - Need researching

? seems Keil is good
### Style
- [X] std::exception
- [ ] throw string / constant
#### Why not
not friendly for programmer
## What exceptions
#### XEncryptError
Base class
#### XConnectionFail
Throw by
```cpp
Start();
StartSucceed();
Wait();
ConnectionAccept();
```
#### ~XUnreconizableData~
~Throw by~
```cpp
Send(char *);
Recv(char *);
```
#### XChannelInterupted
Throw by
```cpp
StartSucceed();
ConnectionAccept();
Send(char *);
Recv(char *);
```
#### ~XPortOccupied~ Replaced by [XConnectionFail](#xconnectionfail)
Throw by
```cpp
Init(const string &, CEncryptor::ERole, TCommunicationHandler);
```
#### ~XTxHandlerFail~ XHandlerFail
Throw by
```cpp
Init(const string &, CEncryptor::ERole, TCommunicationHandler);
Send(char *);
Recv(char *);
```
#### ~XRxHandlerFail~
~Throw by~
```cpp
Init(const string &, CEncryptor::ERole, TCommunicationHandler);
Send(char *);
Recv(char *);
```
#### XBufferOverflow
?? Necessary?
Throw by
```cpp
Recv(char *);
```