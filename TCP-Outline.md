	I. TCP : a standard that defines how to establish and maintain a network conversation
		a. Maintains a connection between the IP(internet protocol) and applications until the two sides have finished exchanging messages.
			i. It breaks app data into packets that networks can deliver
			ii. Both sends and accepts packets
			iii. Manages flow control
		b. TCP/IP STACK
			i. Retransmissions and the need to reorder packets can introduce latency in a TCP stream. 
			ii. Time-sensitive apps (voice, streaming video) generally rely on a transport like UDP(User Datagram Protocal)
				1) Reduces latency by not reordering packets or getting missing data retransmitted. 
		c. UDP VS TCP
			i. TRANSPORT PROTOCALLS
				1) This is what allows multiple apps to run on one internet collection
					a) Roughly 65,000 ports per internet connection.
				2) UDP 
					a)  smaller packet sizes
					b) No connection to create and maintain
					c) More control over data
					d) No compensation for lost packets
					e) No congestion control
					f) Lightweight but unreliable
					g) Message oriented
						i) Data sent in distinct chunks
				3) TCP
					a) Connection based.
						i) Three way handshake
					b) Retransmission of packets
					c) Can implement in-order delivery
					d) Congestion control
					e) Error detection
					f) Need bigger headers than UDP headers
					g) Data doesn't always get sent out immediately
						i) Not good for real time apps
					h) Bigger overhead
					i) TCP is stream-oriented
						i) Continuous flow of data
				4) Which is better
					a) Text communication
						i) TCP is preferred
					b) Multimedia streaming
						i) Either has its advantages
						ii) More recently TCP if the bandwidth is there.
					
				
