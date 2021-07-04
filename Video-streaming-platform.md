Video streaing platform 

		requirements :-
			
			1. user can upload video
			2. user should able to stream video
			3. User should able like/share/comment video
			4. user should subscribe the channel
		
		Non Functional requirements:-
			1. Sclable 
			2. Highly available
			3. security
			
		Scope:-
			
			1. user can upload video
			2. user should able to stream video
			
		API Design :-
			
			1. upload API :- 
				Post Request :-
					stream/media/upload/{userId} File 
				
			2. Streaming API :-
				Get Request
				stream/media/{mediaid}?from_time="from_time"&to_time ="to_time"
		
		Datastore :-
			
			user :- list of videos 
			media:- like/share/restrictions
			
			user :-
				UserId
				name 
				country 
			
			Media :-
				
				mediaId
				mediaLink
				restrictions
				like 
				share
				comment
			
			Message_relation :-
			
				messageId
				userId
				mediaId
			
			message :-
				messageId
			
			file storage :
				path/mediaId/
					to_time
					from_time

			Cache :- Distributed cache/can talk at time of scalabilty
				mediaId
				to_time
				from_time
				chunk
			
			Monitring :- Graphana 
			tracing :- kibana
			logging :- elasticserach

			Deployment tools :-
				Docker 
				Kubernetis
				Jenkins
			
			Load Balancer
			Proxy
			API Gateway

			scalabilty :-
				Mutilnode deployment
				Datastore level duplication/Multi region file storage/bucket level devide
				CDN 
					Pull
			
			availability :-			
			
				NLB :-
					Load balancer -> single point of failing/Active passive/active active
					multi node deployemt
				Multiple region deployemt
		
			Security :-		
				API gateway 
				Proxy