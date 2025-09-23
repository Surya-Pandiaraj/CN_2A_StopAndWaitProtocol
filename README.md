### NAME: SURYA P <br>
### REG NO: 212224230280

# EX. No. 2a : STOP AND WAIT PROTOCOL 

## AIM : 
To write a python program to perform stop and wait protocol.

## ALGORITHM : 
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program

## PROGRAM : 

### CLIENT SIDE :

```
import socket
s=socket.socket()
s.bind(('localhost',8000))
s.listen(5)
c,addr=s.accept()
while True:
    i=input("Enter a data: ")
    c.send(i.encode())
    ack=c.recv(1024).decode()
    if ack:
        print(ack)
        continue
    else:
        c.close()
        break
```

### SERVER SIDE :

```
import socket
s=socket.socket()
s.connect(('localhost',8000))
while True:
    print(s.recv(1024).decode())
    s.send("Acknowledgement Recived".encode())
```

## OUTPUT :

### CLIENT :
<img width="1490" height="492" alt="image" src="https://github.com/user-attachments/assets/79dd717c-5637-411e-8d62-adc6c5ca56ce" />

## SERVER :
<img width="1488" height="821" alt="image" src="https://github.com/user-attachments/assets/ab9b88cd-09c2-4809-aac7-240811d3c2ba" />

## RESULT :

Thus the python program to perform stop and wait protocol has been successfully executed.
