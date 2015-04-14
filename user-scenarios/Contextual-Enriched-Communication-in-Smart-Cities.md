  
_The initial selected user scenarios (Daily Life in a Smart City and Collaborative Governance + may be others) need to be consistent. After final selection we will write for each character a descrption (e.g. Frank, age 28, studies .....) to be used in "Set the Scene" [[Setting-the-Scene]]
. Extend and adapt them in order to address the agreed selection crieteria: 
[[Usage-Scenario--Selection-Criteria]] 

### Smart People

Smart People User Scenario 1: Context based communication wil be used as core scenario for phase 1 - end of April 2015. All other scenarios need to be enhanced and placed into a better flow and context in the following phases 2,3 ... 

#### Smart People User Scenario 1: Context based communication 
 
Alice wants to meet her long time friend Bob. Both are registered users of the communication service provider “TalkNow”. Alice calls Bob who’s identifier she knows, of course. They arrange to meet in a nearby café one hour later and they talk about everybody and his dog. Among other things, Bob tells Alice about a new location he discovered recently and Alice promises to go and visit it with him soon.
A few hours later, Alice receives a call from Lisa, an event manager. They met at a party last weekend and exchanged their contacts. Lisa is a user of the communication service “Participate”. She tells Lisa about a new project. She is on the scout for a location for a business event she is going to organize. What a coincident. Alice tells Lisa about her friend Bob’s discovery and sends her the address. Lisa is very interested and wants to discuss it with her boss Peter, so she calls him. Peter, also a user of “Participate”, likes the idea and recommends an expert for interior decoration by the name Catherine Decorette. 
Lisa drives to the location with the help of the location data provided by Alice. As soon as she reaches her target she searches for Catherine via her directory service and tries to establish a video call with her. Because Lisa does so with a verified and therefor a identity considered to be trustworthy, Catherine accepts the call. They discuss Catherine’s potential employment and Lisa shows Catherine the location.
The quality of the transmitted video stream is that good that Catherine is able to use the stills do draft some of the ideas they discussed during the video call. She submits them to Lisa for further consideration.

##### Actors/ Roles
* private users Alice and Bob
* business users Lisa, Peter and Catherine
* Communication Service Provider
* Identity Provider
* Broker
* Trust Certificate Provider

##### Associated Use Cases:
* [#67 H2H Conversation with QoS](https://github.com/reTHINK-project/use-cases/issues/67)
* [#38 Trust](https://github.com/reTHINK-project/use-cases/issues/38)
* [#1 H2H Conversation with single CSP](https://github.com/reTHINK-project/use-cases/issues/1)
* [#2 H2H inter-domain manageable conversation](https://github.com/reTHINK-project/use-cases/issues/2)

#### Smart People User Scenario 2: Individual contextual services - Daily Life in a Smart City 

Going through her daily life, Alice is collecting data on her smartphone, locally storing locations she frequently visits, sensors she retrieves information from, and news websites about the latest movies with her favorite actor.
Asking her service provider on the basis of these collected data, she is recommended a cinema she hasn’t been to that plays a movie with an actor that people like that also like her favorite actor. Before going to the movies, Alice is also recommended a new restaurant that offers a special opening promotion.
A week later, she is going downtown, and runs into a large crowd that seems to be looking at something. Her smartphone vibrates and notifies her about a new message by someone in the vicinity. She opens the group chat that automatically formed and sees a picture someone has taken and posted to the group: It seems to be from the center of the crowd, there is a street performer. Alice takes part in the conversation pseudonymously.
On her way back home, she sees a note on the highest tree of her neighborhood. On it, there is a QR-code. She scans it with her smartphone and enters a group discussion about the removal of the tree.

##### Actors/ Roles
* Private user Alice and other anonymous private users
* Communication Service Provider
* Identity Provider

##### Associated Use Cases:
* [#15 Retrieving public information from nearby people] (https://github.com/reTHINK-project/use-cases/issues/15)
* [#19 Online social network friends] (https://github.com/reTHINK-project/use-cases/issues/19)
* [#28 Being at a validated area] (https://github.com/reTHINK-project/use-cases/issues/28)
* [#35 Messaging] (https://github.com/reTHINK-project/use-cases/issues/35)
* [#36 Social Network] (https://github.com/reTHINK-project/use-cases/issues/36)
* [#63 H2H Anonymous Conversation](https://github.com/reTHINK-project/use-cases/issues/63)
* [#64 Human Context Presence Management](https://github.com/reTHINK-project/use-cases/issues/64)
* [#44 Discovery of new entities](https://github.com/reTHINK-project/use-cases/issues/44)
* [#36 Social Network](https://github.com/reTHINK-project/use-cases/issues/36)
* [#72 Recommendation by service provider based on context and preference](https://github.com/reTHINK-project/use-cases/issues/72)
* [#71 Recommendation by friend](https://github.com/reTHINK-project/use-cases/issues/71)
* [#78 Interests](https://github.com/reTHINK-project/use-cases/issues/78)
* [#77 Unknown identities](https://github.com/reTHINK-project/use-cases/issues/77)
* [#80 AdHoc community](https://github.com/reTHINK-project/use-cases/issues/80)
* [#85 H2H Partial Anonymous Conversation](https://github.com/reTHINK-project/use-cases/issues/85)
* [#86 H2H Multiparty communication](https://github.com/reTHINK-project/use-cases/issues/86)
* [#71 Recommendation by friend](https://github.com/reTHINK-project/use-cases/issues/71)
* [#72 Recommendation by service Provider based on context and preferences](https://github.com/reTHINK-project/use-cases/issues/72)
* [#15 Retrieving public information from nearby people](https://github.com/reTHINK-project/use-cases/issues/15)

#### Smart People user scenario 3: Tourism in a Smart City

_adapt to let Frank use his "participate" like app that is provided from his home smart city but that is able to be used in other cities like Bersabon_

Frank arrived in Bersabon on Friday morning. In the terminal building of the airport he sees an advertisement of the city app “Participate” and a QR code next to it. He downloads the app and reads through the welcome page and enters a Nickname. In the next step he is asked some questions about himself, his preferences and the Hotel he is staying in to enhance his stay. Perfect! The hotel his envisaged on a map and he can ask for the best route. The application provides him with the quickest public transportation route and best ticket options. Sitting in the underground he looks through some recommendations provided via the application, based on his preferences. He reads about a pub crawl tonight. After he read some comments from other participants he decides to participate since he has no appointment for tonight. After the Hotel check in, he starts his site seeing tour. He searches for the location of the film museum and receives additionally the information, that there is long waiting queue currently. A blinking button saying “Guided Tour in Esperanto” catches his eyeball. He presses the button and a smile runs over his face. Since he has provided his mother tongue during the welcome process he is informed that already 7 other group members from his country have joined the group. The information on the page tells him, that in case more than 7 people request for a conducted tour in Esperanto there will be a tour in 3 hours. He quickly checks in for the group and is informed that for reservation and payment purposes he needs to provide his name and the hotel where he stays for verification purposes. Once the hotel content management system approves his name his group reservation is confirmed. At the museum he quickly finds his group on the map. The tour is perfect and he tells his new party about the pub crawl and gets some other ideas for the next day from them. 

##### Actors/ Roles
* tbd

##### Associated Use Cases
* tbd

### Smart Living 
#### Smart Living User Scenario 1: Smart Health Care

At night, Alice is invited to a party. Arriving to the party, Alice's friend writes her that he cannot make it. Alice does not know anybody else at the party. She queries her service provider for a list of nearby users and retrieves publicly available information from those users to make it easier to strike up a conversation. 
The Party is great and Alice is having a great time but, suddenly, her smartphone started furiously vibrating. It is about her 90 year old grand mother, Carol. She lives alone just a few hundred meters far from the Party location. The notification she has received is serious. The assisting living system installed in Carol's home has reported a possible fall of Carol with very low level of blood pressure according to data captured from different sensors including a live video stream that shows a immobilized image of Carol. Alice immediately decides to leave the Party and run to Grand Mother home while she setup an Emergency Conversation with a specialized Human Assistance. Sensed Data collected from Carol's assisting living system is shared in real-time with the Emergency Human Assistance and a Processing Context service that continuously analyses and updates Carol diagnosis. According to the diagnosis the service decides to add a doctor to the Emergency Conversation in order to provide the most appropriate support. In the meanwhile, Alice arrives to Carol's home and assists her with the remote support of the Emergency Doctor. Fortunately, Carol's recovered with no need to have local intervention of the Emergency Service, What a night!

##### Actors/ Roles
* Identified End User Consumer (Alice, Carol)
* End User Conversation Participant (Alice, Carol, Emergency Human Assistance, doctor)


##### Associated Use Cases
* [#86 H2H Multiparty Conversations](https://github.com/reTHINK-project/use-cases/issues/86)
* [#70 Information reception from a sensor](https://github.com/reTHINK-project/use-cases/issues/70)
* [#65 Human Sensorial Context Management](https://github.com/reTHINK-project/use-cases/issues/65)
* [#43 Hybrid Communication/ Interaction](https://github.com/reTHINK-project/use-cases/issues/43)
* [#41 M2M Group Communication](https://github.com/reTHINK-project/use-cases/issues/41)
* [#6 M2M Seamless connected from different but Trustful domains](https://github.com/reTHINK-project/use-cases/issues/6)
* [#5 M2M Always Connected in Trustful Domains for Multi vendor devices](https://github.com/reTHINK-project/use-cases/issues/5)
* [#87 M2M Workflow Communication Policies](https://github.com/reTHINK-project/use-cases/issues/87)


#### Smart Living User Scenario 2: Smart Health Care - Enriched Activity Communication within an e health Service

* Alice is a young girl who practices sport regularly. She uses sensors that monitor her vital signs (pulse, oxygen capacity, etc) and mobile applications that monitor her training sessions and competition events (speed, timing, distance, geolocation, cumulative altitude, calories, etc). All this information is sent to the monitoring center in real time where it is processed to offer recommendations and warnings if required. Alice can complete this information with her feelings after the session or even she can make a video call with one of the experts.

* Bob is a sixty-two year old man with cardiac diseases that needs a routine monitoring of certain vital signs provided by medical sensors. Some of them are wearables but he also needs measures from devices at home or at hospital. If Bob suffers an alert from one of the wearables sensors, an expert from monitoring center will contact him by phone to clarify his activity and his position. If Bob doesn’t answer the call, a geolocation message is sent from Bob’s mobile phone to the monitoring center to act according the assistance protocols.

##### Actors/ Roles
* Sensors
* Humans (Patient, Medical assistance service)

##### Associated Use Cases:
* [#1 H2H Conversation with single CSP](https://github.com/reTHINK-project/use-cases/issues/1)
* [#69 Data Call (M2M)](https://github.com/reTHINK-project/use-cases/issues/69)
* [#70 Information Reception from a sensor](https://github.com/reTHINK-project/use-cases/issues/70)

#### Smart Living User Scenario 3: Conetxt based communication - Neighborhood communication & interaction services

Bob has moved to Bersabon and wants to meet new friends with similar hobbies and interests in his new neighborhood. He is registered as user of communication service “TalkNow”. Once he moved to Bersabon, he received an information by "Talk Now" that he could get in contact with people in Bersabon easily allowing a service called "Participate" to collaborate with "Talk now". Bob is happy, since suddenly he has the opportunity to start a contact request about who in his neighborhood is interested to meet Sunday in the park for playing football. Bob’s contact request will be showed at a pin board (within Participate) of every neighbor of Bob, who has specified “football” as a hobby in their profile. Bob’s contact request will be posted not only on the pin board of those neighbors, who are using the same communication service as Bob, but at the pin board of all neighbors, whose communication services provide an interface to “Participate”. All neighbors of Bob, who retrieve Bob’s contact request in their pin board, are free to answer it. Bob has the possibility to create a group and add all interested neighbors to his group. Bob as well as all other members of the group are able to start a group audio or video call or a group chat with all other members of the group with a single click. @pchainho: I would suggest to have a notification about a recommendation to subscribe the "Bersabon" Group where different members area using the Participate App but other members could use other Apps not just Participate

##### Actors/ Roles
* tbd

##### Associated Use Cases
* tbd

### Smart Governance: 
#### Smart Governance User Scenario 1: Mobile location based sensing 
_ @pchainho: who is the Participate service provider? the City Authority? It would be nice to show interoperability with other Apps eg Peter could use another App._

It is Friday and we follow 29 year old Lisa, Peter a 45 year old head of an event agency.

Due to a job offer in a new Event agency Lisa recently moved to Bersabon. On arrival a friend told her to download the city app “Participate”, which provides all relevant information for newcomers, including on line city registration, Questions &Answers or textual feedback options to the authorities. She could even call someone from the authorities during the opening times out of the application! 

Lisa uses her new bicycle, public transport and car sharing to move within the city. Since she needs to travel a lot across the city and to avoid rushing into any sudden route disturbances, she accepted the integrated location tracking function, which tells her the best transportation option for a requested route based on real time city traffic information. In addition if she uses her bike, she receives routing information avoiding heavy air pollution or the optimal “green traffic light”  tour for her way. Today she uses the city tram to commute. Suddenly her phone vibrates and she sees on the screen a notification from the authorities via “Participate”. She opens the notification, reads through the information (a new building is under construction) and is directed to voting request: 

    Due to a construction project your tram line needs to stop operation two weeks. Which time fits best to you?

        A) Easter holidays	B) First two weeks in May 	c) Last two weeks in May

She quickly checked her schedule and selected a) since she was going on vacation for most of the time. After
 selecting her choice, she views the current standings-report and is happy to see, that a majority voted for her choice as well. She reads again through the information and comments concerning the new building, since the entrance hall could be interesting for events. As she detects a question concerning usage of the building for future events, she adds her comment and proposes to exchange further information on this topic with this unknown person. 

Arriving at the agency she wants to tell her boss Peter about it, but he’s not in town today. Therefore she shares the context with him and writes him a message him about the building and her idea concerning the entrance hall. Although Peter is using “Participate” as well, he did not receive the vote, since he is not in town.    

She smiles as she receives an incoming call from Peter within Participate. Peter is quite enthusiastic about her idea and asks for additional information, but Lisa could not help  him. Therefore Peter tells her, that he will ask his questions within the “city group”, which interconnects business and city authorities in a closed group. Since he finds Lisa’s idea interesting he posts a question concerning the building and the final building completion date.   

##### Actors/ Roles
* tbd

##### Associated Use Cases
* tbd

#### Smart Governance User Scenario 2: Anonymous Mobile Collaborative Governance

The city administration of Bersabon is planning to rebuild an old, historic building that has been mostly destroyed by an earthquake. As the project would be very cost intensive, the city administration wants to allow the people of Bersabon to discuss the matter. In order to preserve privacy, everyone should be able to join the discussion anonymously as an optional feature. Communication with the discussion platform is facilitated via an open platform, which allows any communication client to submit messages and follow the general discussion. Identities of the participating individuals are checked by a background service.
Alice wants to participate in this discussion. She is made aware of the discussion platform via QR codes on billboards around town. She scans one of these barcodes and is forwarded directly to the discussion. Now, Alice can send messages, which are then published anonymously. This allows the people of Bersabon to argue about benefits and drawbacks of the project without getting to know each other's identity. Anyhow, in case a participant publishes illegal of offending material, the city administration of Bersabon is able to trace the material back to it's author.

##### Actors/ Roles
* tbd

##### Associated Use Cases
* [#63 H2H Anonymus Conversation](https://github.com/reTHINK-project/use-cases/issues/63)

#### Smart Governance User Scenario 3: Neighbourhood scenario

Marie, her husband Bernard and the two children aged 2 Frederick and 5 Julia live in a nice terrace house in a quiet neighborhood in the outer areas of Bersabon. It is lovely sunny day and Marie is on the way to their Kindergarten to pick up the childrern. She loves the option to ckeck via the Kindergarten application "Tweety" if her kids are well. Once she iniates the video surveillance service, the service recognises her and zooms to the kid she selects. She smiles as she could see how Julia seems to explain to another kid the structure of a little bridge build in a sandbed. 
Suddenly the phone vibrates and she receives a notification from "Participate". She reads through information provided by city authorities, that they plan to close their kindergarten. She is not overwhelmed! Besides the given information and Q&A section, she looks also at the current comments of other citizens. Since she knows that Linda and Karl, two other parents she knows well, will have the same problem, she sends a text message to them parents in order to meet and discuss the matter face to face. While doing that she receives a phone answering request from a person called Carol. Since she doesn’t know a “Carol” she wants to refuse the call, while she detects an icon next to her name. Since the icon is identical with the logo of her kindergarten it reminds her, that Carol is therefore also part of the parent community of the kindergarten and she accepts the call. Carol asks her about her about the planned new position of the kindergarten and which option she would prefer. But Marie hasn’t seen the voting request yet. After the phone call she reads through the urban planning information of Bersabon
‘s authorities. Via “Participate” she writes Bernard a message out of this context, to check that information as well. Bernard who has been in some meetings all day receives a notification about changes in “Participate”. Although he knows that the information is from Marie he did not open it directly since he received via “Participate”. Therefore he knows that it has to deal with any city related topics and is therefore less urgent. Having some time now, he scrolls through the information and checks the new situation. He writes back to Marie about his thoughts and waits for her final decision to set up his vote.       

##### Actors/ Roles
* tbd

##### Associated Use Cases
* tbd

### Smart Econonmy

#### User Scenario 1: HOTEL GUEST WEB APPLICATION

Their dedicated meeting place is the Old Inn Smart Boutique Hotel. It is a small and cosy Apartment Hotel located in old downtown of Bersabon. The nice old building includes also the Cafe Night&Day and is well known among the digital scene. It targets young entrepreneurs that love enjoying city life in combination with a relaxed place for work and meet. 
Old Inn takes advantage of advanced IoT technologies where each room can be dynamically and automatically configured to fulfill guests preferences including room decoration (e.g. digital paintings and environmental lights), room temperature, mattress stiffness, etc. It also take advantages of being located in a smart city offering tourist recommendations according to real time data provided by smart city of Bersabon services e.g. visit planning, tickets reservation, etc according to queues length and weather forecast. It was one of the first Apartment Hotels accepting the usage of customers power supply contracts in rented apartments.

A web application for hotel is available for their guests, so they can choose amenities in advance and control with their guest-room phone/tablet lights, TV, blinds.

In particular the use case will proceed as following: 
* Guest will book a room in the Hotel Booking portal. 
* After book his room, the guest is able to select the amenities available in his room.
* The user selects the amenities needed during his stay (razor, hair dryer, yoga mat, mineral water) and demands the highest speed Internet access prior the check in hour and expiring 4 hours after his check out time.
* Prior his arriving, he receives a code to access the hotel Wi-Fi and control his room.
* The guest arrives before the check in hour, but since he purchased the Wi-Fi access to be used before check-in he is allowed to use Internet.
* Once he is checked in the room, he is able to use the web application, in his smart phone/tablet, to control the lights, blinds and TV.
* The guest is already at the bed, but the lights at the entrance are on. He turns off all the lights and programs the TV alarm clock and the blinds to open at 6:00 am.
* At the check out the guest choose to include in the main bill the additional cost of Wi-Fi, but to pay the complimentary amenities in a second bill. 
* The guest is waiting for his taxi, but he is allowed to use the hotel Wi-Fi during 4 extra hours. He is not able to see the remote control functionality in the web application. 

##### Actors/ Roles

* Hotel guest
* Guest Web application
* Hotel room sensors & actuators: lights, TV, blinds
* Amenities administration system
* Wi-Fi administration system
* Charging System
* Hotel staff

##### Associated Use Cases
* [#5 M2M Always Connected in Trustful Domains for Multi vendor devices](https://github.com/reTHINK-project/use-cases/issues/5)
* [#6 M2M Seamless connected from different but Trustful domains](https://github.com/reTHINK-project/use-cases/issues/6)

#### User Scenario 2: SMART WEAR APPLICATION (?)

A web application is able to discover and gather the different data (and brands) coming from “smart wear” such as tennis shoes, shirts, clocks, belts, etc. The data comes in different formats but the system parse and correlates the information. The data is available as a dashboard in the website and the user is allowed to share this data with his fellows (social network), coach or with social security.


##### Actors
* User
* Web application
* Smart wear
* third party

##### Associated Use Cases
* [#5 M2M Always Connected in Trustful Domains for Multi vendor devices](https://github.com/reTHINK-project/use-cases/issues/5)
* [#6 M2M Seamless connected from different but Trustful domains](https://github.com/reTHINK-project/use-cases/issues/6)

#### User Scenario 3: APARTMENT RENTAL MONITORING AND CONTROL APPLICATION

A web application for people who rent their apartments is able to provide a temporary and limited control of the lights and appliances to the tenders. The application provides an insight of the power consumption, allows controlling remotely power outlets and provides a temporary Wi-Fi connection. The householder defines the Internet policies (bandwidth, content filter, expiring date, etc.) and is able to see the electricity consumed by the tenant.  When the contract between the tender and householder finish, the tenant is not able to control or have any insight of the apartment. 

##### Service Subscription
* The householder subscribes to the rent apartment portal to rent his apartment during the holidays. He has some smart appliances, sensors in the lights and power outlets. 
* Once he is registered he is able to use the web application, with this he is able to discover all the sensors available at his apartment. He configures his dashboard view, and the view to his guest. For example, some power outlets, as the one used by the refrigerator won’t be allowed to be switch off by any guest.
* The user configures the policies to use the Wi-Fi Connection. He allows to navigate in any portal but denies P2P communication, since he doesn’t want to be charged with a fine. He decided that Wi-Fi connectivity should expire the last day of his guest at 3:00 pm. He also sets the system to deliver a welcome message to the tenant.
* Someone coming from another country wants to rent the apartment during 5 days and arrange his stay via the rent apartment portal. He receives a message with an access code to the web application.
* When the tenant arrives at the apartment, he is able to access to the web application, where grants him access to Internet and see the welcome message of the householder.
* The tenant is able to see the dashboard of sensors and power consumption at the web application.
* He wants to download some music in a P2P site, but he is not able to do it.
* When he is on his way to the subway, he receives an alarm that the iron is turned on and he comes back inmediatly. 
* At the time of his check out, the application verifies that he didn’t exceed the electricity threshold and disable the Wi-Fi connection.

##### Actors/ Roles
* Householder
* Guest/tenant
* Rent Apartment Web Portal
* Web application
* Apartment sensors:  lights, appliances, smoke & fire alarms, power outlets
* Wi-Fi access point

##### Associated Use Cases
* [#5 M2M Always Connected in Trustful Domains for Multi vendor devices](https://github.com/reTHINK-project/use-cases/issues/5)


### Smart Health Care

#### User Scenario 1: Emergency medically assisted intervention

Alice an injured person is rescued by a team providing elementary first aid. Alice is fitted with embedded devices to monitor her physiological parameters. The intervention is filmed and broadcasted in real-time to the Emergency Relief Center (ERC). The physiological parameters of Alice when available are also transmitted to the center. The center supports the intervention by providing if necessary, advanced medical advices to the intervention team. In the case where Alice has been identified, the ERC may consult her medical record and may transfer the relevant information to the response team. If Alice should be hospitalized, the ERC determines and warns the most appropriate hospital to welcome her. The hospital anticipates Alice 's arrival. The ERC establishes a direct contact between the response team and hospital destination that takes over.

##### Actors/ Roles
* injured person
* response team
* sensors
* ERC support team
* hospital team
* medical records data basis

##### Associated Use Cases
* tbd

#### User Scenario 2: Emergency intervention in a disaster 

Alice is responsible of an intervention team specialized in disasters. Each member of the team has during operations, a camera, a microphone and headphones as well as embedded devices to monitor the level of immediate danger of the disaster. This information is transferred in real-time to Alice who organizes and conducts from her control station, the overall outcome of the intervention. Alice assesses risks to which her team members are submitted and accordingly defines and deploys her strategy to fight against the disaster. Alice communicates with her team by favoring in the downward direction, the communication mode of 1 to n; 1 to 1 communications are however possible between Alice and one member of the team or between team members.

##### Actors/ Roles
* Team leader
* team member
* sensors 

##### Associated Use Cases
* tbd

### Smart Environment

Develop user scenario using city wide sensors e.g. using air sensors in streetlights, smart bins

### Smart Mobility

Develop user scenarios towards sharing economy, smart logistics - e.g. drones, autonomous driving