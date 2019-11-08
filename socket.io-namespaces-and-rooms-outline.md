	I. NAMESPACES
		• Allows you to "namespace" sockets
		• Aka assign different endpoints or paths
		• Whats the point?
			§ To minimize the number of resources (TCP connection) and separate concerns within your app by introducing a separation between communication channels
	II. Default namespace
		a. /
			• As in single slash. 
		b. Namespace is identified by io.sockets or io
			• io.sockets.on('connection', function(socket{}
			• io.emit() = io.sockets.emit()
		c. Each namespace emits a connection event the receives each Socket instance as a parameter
	III. Custom namespace
		a. Call the 'of' function the server side
			• Io.of('/my-namespace'
		b. Client side can connect to that namespace
			• Const socket = io(/my-namespace

	I. Rooms
		• Within each namespace you can also define arbitrary channels that sockets can join and leave.
		• You can call join to subscribe the socket to a given channel
			• 'to' or 'in' when broadcasting or emitting
				□ io.on('connection', function(socket){
				socket.join('some-room')}
				□ io.to('some-room').emit('some-event')
				□ To leave call 'leave' in the same fashion
	II. Default Room
		• Each socket automatically joins a default room that has a unique identifier
			• Socket#id
	III. Sending messages from the outside-world
		• If you want to emit events to sockets in socket.io namespaces/rooms from outside the context of your socket.io processes
		• MODULES
			• REDIS Adapter- socket.io-redis
				const io = require('socket.io')(3000);
				const redis = require('socket.io-redis');
				io.adapter(redis({ host: 'localhost', port: 6379 }));
				
			• An Emitter
				const io = require('socket.io-emitter')({ host: '127.0.0.1', port: 6379 });
				setInterval(function(){
				io.emit('time', new Date);
				}, 5000);
				
				
			
		
	
