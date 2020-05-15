1. Tx / Rx function object <= socket write & socket lister
1. NOTE: first parameter of the Init: if "TCP" then socket accept for RX side
1. Class inherited: TCPEncryptRx/Tx Sub class <- AbstractEncryptRx/Tx <- AbstractCommunication
1. read from cmd line arg
    * ~path~ name of the text file
    * ~-t directly input the text~
    * ~-i interactive~ **TOO Complicated**
1. Print <= intermediate data (encoded) <= third party view
1. output <- log key exchanging, keys, intermediate data, ~original text~, decode text
1. separated log file for decode text => diff for comparing