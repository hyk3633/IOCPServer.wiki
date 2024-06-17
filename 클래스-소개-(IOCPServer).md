# IOCPServer
- DBConnector 객체 생성 및 초기화
- 서버 동작을 위한 소켓 생성 및 초기화
## Code

<details>
    <summary> 소켓 생성 및 초기화 </summary>
    <div markdown="1">

```c++
bool IOCPServer::InitializeServer()
{
	// DB 초기화 및 연결
	if (dbConnector->Initialize())
	{
		if (dbConnector->Connect() == false)
			return false;
	}
	else return false;

	// WinSock 초기화
	WSADATA wsaData;
	int result = WSAStartup(MAKEWORD(2, 2), &wsaData);
	if (result != 0)
	{
		cout << "[Error] : Failed to initializing WinSock!" << endl;
		return false;
	}

	// 리스닝 소켓 생성
	listenSocket = WSASocket(AF_INET, SOCK_STREAM, 0, NULL, 0, WSA_FLAG_OVERLAPPED);
	if (listenSocket == INVALID_SOCKET)
	{
		cout << "[Error] : Failed to creating a socket!" << endl;
		WSACleanup();
		return false;
	}

	// 소켓에 IP 주소 및 포트 번호를 바인딩 하기 위한 IPv4 패킷용 주소 구조체
	sockaddr_in serverAddr{};
	serverAddr.sin_family = AF_INET;
	serverAddr.sin_port = htons(SERVER_PORT);
	serverAddr.sin_addr.S_un.S_addr = htonl(INADDR_ANY);

	// 소켓 바인딩
	result = bind(listenSocket, reinterpret_cast<sockaddr*>(&serverAddr), sizeof(serverAddr));
	if (result != 0)
	{
		cout << "[Error] : Failed to binding socket!" << endl;
		closesocket(listenSocket);
		WSACleanup();
		return false;
	}

	// 소켓 리스닝 시작
	result = listen(listenSocket, 5);
	if (result != 0)
	{
		cout << "[Error] : Failed to listening a socket!" << endl;
		closesocket(listenSocket);
		WSACleanup();
		return false;
	}

	cout << "[Log] Successfully initialzed server!!" << endl;

	return true;
}
```
<br>
    </div>
</details>

<br>
- 클라이언트 연결을 수락하는 어셉터 스레드 생성
<br>
- 클라이언트가 전송한 패킷을 수신하여 처리하는 워커 스레드 생성

## Code
<details>
    <summary> 어셉터 스레드 및 워커 스레드 함수 </summary>
    <div markdown="1">

```c++
void IOCPServer::WorkerThread()
{
	int result;
	DWORD recvBytes;
	SocketInfo* completionKey;
	SocketInfo* recvSocketInfo; // unique ptr?

	while (1)
	{
		// IO 완료된 작업 꺼내오기
		EnterCriticalSection(&critsecWork);
		result = GetQueuedCompletionStatus(iocpHandle, &recvBytes, (PULONG_PTR)&completionKey, (LPOVERLAPPED*)&recvSocketInfo, INFINITE);
		LeaveCriticalSection(&critsecWork);
		if (!result || !recvBytes)
		{
			HandleDisconnectedClient(recvSocketInfo);
			closesocket(recvSocketInfo->socket);
			free(recvSocketInfo);
			continue;
		}

		if (recvSocketInfo == nullptr) continue;

		recvSocketInfo->wsaBuf.len = recvBytes;

		int packetType;
		stringstream recvStream;

		recvStream << recvSocketInfo->wsaBuf.buf;
		recvStream >> packetType;

		// 함수 포인터로 패킷 처리
		if (packetCallbacks.find(static_cast<EPacketType>(packetType)) != packetCallbacks.end())
		{
			packetCallbacks[static_cast<EPacketType>(packetType)](recvSocketInfo, recvStream);
		}
		else
		{
			//cout << "[Error] : Invalid packet type! ( " << packetType << " )\n";
		}

		Recv(recvSocketInfo);
	}
}

void IOCPServer::AccepterThread()
{
	int result;
	SOCKET clientSocket;
	sockaddr_in clientAddr;
	int addrLen = sizeof(clientAddr);
	DWORD recvBytes = 0;
	DWORD flags = 0;

	while (1)
	{
		clientSocket = WSAAccept(listenSocket, reinterpret_cast<sockaddr*>(&clientAddr), &addrLen, NULL, NULL);
		if (clientSocket == INVALID_SOCKET)
		{
			cout << "[Error] : Failed to accept a socket!\n";
			closesocket(clientSocket);
			return;
		}

		socketInfo = new SocketInfo();
		socketInfo->socket = clientSocket;
		socketInfo->wsaBuf.len = PACKET_SIZE;
		socketInfo->wsaBuf.buf = socketInfo->msgBuf;

		// iocp에 클라이언트 소켓 등록
		iocpHandle = CreateIoCompletionPort((HANDLE)clientSocket, iocpHandle, (DWORD)socketInfo, 0);

		cout << "[Log] : A new player has been connected.\n";

		result = WSARecv(socketInfo->socket, &socketInfo->wsaBuf, 1, &recvBytes, &flags, &(socketInfo->overlapped), NULL);
		if (result == SOCKET_ERROR && WSAGetLastError() != WSA_IO_PENDING)
		{
			printf_s("[Error] : Failed to IO Pending : %d", WSAGetLastError());
			return;
		}
	}
}
```
<br>
    </div>
</details>