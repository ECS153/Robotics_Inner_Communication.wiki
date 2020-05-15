# External Documentations
As for what is this project for, please refer to the
[README.md](https://github.com/ECS153/Robotics_Inner_Communication/blob/master/README.md). 

As for the platform that this project is aimed at and (up to now) mainly tested on, please refer to
[HKU RoboMaster Automation-2019](https://github.com/HKURoboMaster/automation_2019). 
This platform is based on 
* HW: [STM32F4](https://www.st.com/en/microcontrollers-microprocessors/stm32f4-series.html)
* OS: [FreeRTOS](https://freertos.org/)
* Communication Devices: CAN & UART
* Application level software: 
[self-defined](https://github.com/HKURoboMaster/automation_2019/blob/infantry/doc/en/readme.md)
* Protocol: 
[self-defined](https://github.com/HKURoboMaster/automation_2019/blob/infantry/doc/en/protocol.md)

Hopefully you may find helpful documentations and explanations via those links for our infrastructure.

Despite only STM32F4 with FreeRTOS as testing platform up to this moment, we are intent
to pubish the robust outcome (if any) in to static C++ library. Thus, other platforms might
be able to utilize the same ideology regardless their underlying logic.

# How to deploy the project

**NOTE: Under work!**
**Hence, you may find the result is quite disappointing when executing the following steps**

We offers two ways to deploy. 
1. Download the source code and `make` locally
1. Download the published static library for certain architecture from the
[release](https://github.com/ECS153/Robotics_Inner_Communication/releases)
## Make command and repo structure
After downloading the repo, you can find there are 2 folders you may feel interest in:
* `./src`, where the `cpp` source codes are contained
* `./inc`, where the header files, i.e. `*.h` or `*.hpp` are contained

After `make` or `make test`, several more folders are to be created
* `./obj`, where the object files are included
* `./bin`, where the binary files, including the static library if you use `make` or the 
executable file `simulator` if `make test`
* `./test`, for the necessary resources and logs for simulative testing

If you are using the `make test`, then you can try to execute
```sh
touch test/plain_text
# try to enter some text there
bin/simulator plain_text
```
The simulator will create 2 hosts, communicating via TCP, conducting
the encryption procedure we designed, and prompting the outcome. 

**NOTE: Requisites**
1. `g++` if you would like to run `make test`
1. Compiler for your arichitecture; put the path to the compiler into the
[`Makefile`](https://github.com/ECS153/Robotics_Inner_Communication/blob/master/Makefile#L13)

## Include the library into your project
_You may directly jump to this step if you are using the second option
[provided above](#how-to-deploy-the-project)._

The detailed steps depend on what IDE you are using. The following steps is based on ARM Keil:

1. Copy the `main.hpp` into the included path of your project, and rename it as `encrypt.h`
1. Right click the root group of your project and use the "Add file to Group "XXXXX" " in the popup menu
1. Select the LIB file wihch is just created / download by you
1. Coding & Compile

## How to utilize the library
_Only a brief introduction here. For the entire set of API, please go to (???TODO)[#]_
#### First of all, start the FSM
```cpp
auto en = CEncryptor.NewInstance();
//prototype std::shared_ptr<CEncrptor> CEncryptor.NewInstance();
en->Init("UART", CEncryptor::ERole::Tx, uart_tx/*the function object for putting message into Tx queue*/);
en->Init("UART", CEncryptor::ERole::Rx, uart_rx/*the function object for getting message from Rx queue*/);
```
#### Establish connection
```cpp
en->Start();
while(!en->StartSucceed())
{
    //yield the thread for some time
}
```
#### Waiting for connection
```cpp
en->Wait();
while(!en->ConnectionAccept())
{
    //yield the thread for some time
}
```
#### Communication
```cpp
//sender
en->Send(data/*byte array of type char * */, n/*length*/);
//receiver
en->Recv(data/*buffer array for carrying the plain text*/);
```