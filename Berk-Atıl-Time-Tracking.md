<details>
  <summary>CmpE 451</summary>

# Weeks Before 02.11.2021
* I discussed our requirements and and sequence diagrams with my team members and also our customer.
* I changed one of the sequence diagrams ([commit](https://github.com/bounswe/2021SpringGroup6/wiki/Sequence-Diagrams/2ed955bc2511872e338700841f11bc62ea866547))
* I studied Django, I learn the basics. I understood how to to structure the project.
* I initialized our back-end API (Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/154))
  * [Initialization commit](https://github.com/bounswe/2021SpringGroup6/commit/6c35fd49e96bc41c108c0b208fb735c0f9f57f50): Here I initialized our API with Django
  * [Requierments and conda yml commit](https://github.com/bounswe/2021SpringGroup6/commit/f3d5a5288e1b89047d7c04ddbfea3de6bcd11b74): Here I added a requirements file with specific library versions and also exported my conda environment so that we have a consistency. As a result, the problems related to library versions will be minimized.
  * [Secret key deletion](https://github.com/bounswe/2021SpringGroup6/commit/d9378c14ce4423f2368a6013ab64fad2546872db): I deleted the django secret key which was pushed by mistake.
  * [Validators and basic models](https://github.com/bounswe/2021SpringGroup6/commit/4ee56b8041c34303988e0567b0ba27c8a5d8d399): I added some validators and some db models.( The related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/181))
  * [Block table model](https://github.com/bounswe/2021SpringGroup6/commit/64bda2a41145afd2a8cddf653189a1e77c06d959) : I added the db model and validator for blocking relationship. (The related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/182))
  * [User model change](https://github.com/bounswe/2021SpringGroup6/commit/326cc8b70b306f17ff38be68e5d333753873b9c5): Since we decided to use authorization system in Django, I changed the definition of User model. (The related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/187))
* I studied how to configure postgresql in Django (Related commits are below)
  * [Postgre](https://github.com/bounswe/2021SpringGroup6/commit/c5d2433cdffd24f459874eea58ac00676336d4ff): I added postgre config into our system. (The related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/157))
* I started writing Register endpoint (Related commits are below and the related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/188))
  * [Beginning of Register Endpoint](https://github.com/bounswe/2021SpringGroup6/commit/d005f6e4ed85834a178751180fb9f430ad1474e2): I started writing an endpoint for register functionality.

# Week starting on 02.11.2021
* I continued working on Register endpoint (Related commits are below)
  * [Tests and bug fix](https://github.com/bounswe/2021SpringGroup6/commit/7951ebb89b2b9c4f52472940482a64a9315f0b0b): I added unittests and also as we talked with Elif, I changed the code to sent the validated data
  * [Sport name model change](https://github.com/bounswe/2021SpringGroup6/commit/8a36fd129cdab93fb4795f1afe6374429aedd865): I changed the primary key of the Sport model to its name because it will be easier to add user skill levels during registration.
  * [Bug fix about user validator and deletion of unnecessary checks in register endpoint.](https://github.com/bounswe/2021SpringGroup6/commit/41cb3019a573ab96bab4731b261ac94e7b1d28eb)
  * [Bug fix about the user validator and adding more meaningful response mssage](https://github.com/bounswe/2021SpringGroup6/commit/0d6ba8373fae18169a6af4cc65d8882e4970ad0c)
  * [Message filed into the response](https://github.com/bounswe/2021SpringGroup6/commit/273eb5d0faccd2eb7518415850b2ec3b2727a61d): As we talked with Elif, I added message field into our response to add response messages. In the future we will also use message codes.
  * [Register test bug fix and adding path field](https://github.com/bounswe/2021SpringGroup6/commit/61f04f28508e572a92ad17940bc4f01b76544643)
  * [Register bug fix](https://github.com/bounswe/2021SpringGroup6/commit/63b4de02fecb94651604577cdbe3bc818f64c912)
  * [Return user object after it is added to the db. We do that to make our job easier during tests](https://github.com/bounswe/2021SpringGroup6/commit/6e5e8e6a2c5cdcf49dbfa67a4cf39f9602c39cc5)
  * [Register test bug fix](https://github.com/bounswe/2021SpringGroup6/pull/217/commits/4a2b580f423c9dcb7b75b42efbe3cc9878fa03ff)
* I stared working on get user endpoint (Related commits are below, the related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/200)):
  * [Initial commit for get user endpoint](https://github.com/bounswe/2021SpringGroup6/commit/c04d6b30830c01df371bee9d7309e40a52bca420)
  * [Addition of the url](https://github.com/bounswe/2021SpringGroup6/commit/375733552732f0a38b0d81e3a63e516e048da36c)
  * [User serializer is added so that we can return the user object easily](https://github.com/bounswe/2021SpringGroup6/commit/74b1af341f1b8e9e6ec157fe9fedaa9ef717a690)
  * [Message Field into the response](https://github.com/bounswe/2021SpringGroup6/commit/d0ddcf982daebbebe5bac79fcd0c9a1742e082d4)
  * [Unittests](https://github.com/bounswe/2021SpringGroup6/commit/1e3f1747f5f2867f4ad80f71591d4ca515fce79b)
* I have added a helper function to create a user for tests(Commit is [here](https://github.com/bounswe/2021SpringGroup6/commit/a2e84913385f755535343690319cfcb7a5ce2586), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/209))
* I have added docker files(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/212))
  * [Docker files are created and typo in the name of requirements file is fixed](https://github.com/bounswe/2021SpringGroup6/commit/83f16d65cc85f44312fcdd8ef2a9d051c1652df7)
  * [fix bug in the docker compose file and add environment variables into the app](https://github.com/bounswe/2021SpringGroup6/commit/7409b44843789c458bff1592bb00ac900e85899b)
* I have added functionality that before application starts, supported sports are added into our database, related commit is [here](https://github.com/bounswe/2021SpringGroup6/commit/c8b5f2c1abfaac277f94986fc05a0648374239b2)
* I have added the code to get secret keys, passwords etc. from .env file (related commit is [here](https://github.com/bounswe/2021SpringGroup6/pull/212/commits/7409b44843789c458bff1592bb00ac900e85899b))

# Week Starting on 09.11.2021
* I continued working on Get user end point(Related commits are below)
  * [As we talked in the group meeting, get user endpoint should check if the user wants to see own data or not. Based on this, information that should be returned should change. For now, we haven't implemented visibility so I have just added the if condition and todo](https://github.com/bounswe/2021SpringGroup6/commit/c35856fa445dfdb3f854c102f0ebd61899059acc)
  * [I made the get user endpoint compatible with scheme and activity scream](https://github.com/bounswe/2021SpringGroup6/commit/9cf752a64dc7576a236344023dac2d539a831ea2)
  * [I fixed the bug stemming from removing authentication](https://github.com/bounswe/2021SpringGroup6/pull/224/commits/e7180331911f7faf2453bb759db9a9688d6ceb42)
* I implemented get sports endpoint(Related commit is [here](https://github.com/bounswe/2021SpringGroup6/pull/220/commits/cfbfa9158a6d1c1f47c17cad083ed1ec689ab233), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/220))
  * [I removed the authentication requirement for this, since it is possible to get them during registration etc.](https://github.com/bounswe/2021SpringGroup6/pull/220/commits/f996d41fb2a86c06419cdc2b59093fa31b1e4810)
* I started implementing update user endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/234)).
  * [Initial implementation is made, also as we talked before I make the email field unique](https://github.com/bounswe/2021SpringGroup6/commit/23ad5315ff407ed6b574c92272c076dbd54dff87)
  * [Tests are added](https://github.com/bounswe/2021SpringGroup6/commit/b98c28c7a438c178be5ddd3091dc13f9db5e7b91)
  * [I made the transaction atomic so that rollback is possible, also added check if the skill exists](https://github.com/bounswe/2021SpringGroup6/pull/234/commits/5c11ad962bda2527cf67ccc22f0a1b49d17ea66f)
* I changed the response messages of the register based on the integrity error, also made the transaction atomic(related commit is [here](https://github.com/bounswe/2021SpringGroup6/pull/226/commits/61c211724721397c16a647f5b9024d9714b639e6), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/226))
* I made the gender field character(related commit is [here](https://github.com/bounswe/2021SpringGroup6/pull/227/commits/a2b3d05d3ed58444f887d3774ab4a5e13a37041a), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/227))
# Week Starting on 16.11.2021
* I fixed the bug related to first name, I fixed the bug related to external sports api(Related commits are [sports api](https://github.com/bounswe/2021SpringGroup6/pull/249/commits/7909fe5ae7c5579162f6d1b9fb3bdcedf7f369c6), [name bug](https://github.com/bounswe/2021SpringGroup6/pull/249/commits/de43ecf9924f2627bb1444b716bc47d935bc1fd2), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/249))
* I have started implementing Set visibility endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/250))
  * [add set visibility endpoint, change get user message for unauthorization](https://github.com/bounswe/2021SpringGroup6/pull/250/commits/b0420ec314771c25aadc21f3f17b768ff41043c7)
  * [bug fix](https://github.com/bounswe/2021SpringGroup6/pull/250/commits/44ac52cd2ed6874730c157b97e82d61591eb3384)
* I have started implementing Block endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/252))
  * [add block endpoint](https://github.com/bounswe/2021SpringGroup6/pull/252/commits/acfaae0e4cef0189e523373571380628209d4d78)
* I have started implementing Delete user endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/253))
  * [add delete endpoint](https://github.com/bounswe/2021SpringGroup6/pull/253/commits/8bcc3644818cf9311f5e88cddf4bd2924c59d4ef)
* I have made get sports endpoint compatible with Scheme(Related commit is  [here](https://github.com/bounswe/2021SpringGroup6/pull/251/commits/6d11bbddc527e01dc4e75fbe8243d1cc9ea1620a), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/251))

# Week Starting on 23.11.2021
* I have started implementing Unblock endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/254)
  * [unblock is implemented](https://github.com/bounswe/2021SpringGroup6/pull/254/commits/48b5177e30f75057a00fcc48d44124270c125366)
# Week Starting on 30.11.2021
* I have started updating get user endpoint so that visibility checks are done(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/264))
  * [get user is modified, now visibility of attributes are checked.](https://github.com/bounswe/2021SpringGroup6/pull/264/commits/5582e06de1dd7352c4a7ec364a251f9495746427)
  * [test is added](https://github.com/bounswe/2021SpringGroup6/pull/264/commits/20749e463824e7fa05caf7634115dbf6dbcf4932)
* I have started implementing get blocked users endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/265))
  * [get blocked users is implemented](https://github.com/bounswe/2021SpringGroup6/pull/265/commits/ebe78b56262c351e71cd13eb51776aa3a88f8ec1)
* I have started implementing get event endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/278))
  * [get event endpoint and the related serializer are added](https://github.com/bounswe/2021SpringGroup6/pull/278/commits/860c3ca9264d9c8c4e031b5c14028b38a3c000cb)
  * [get event tests](https://github.com/bounswe/2021SpringGroup6/pull/278/commits/9e1d313a57806f65eb7b05858597a93ad69f3335)
  * [bug fix](https://github.com/bounswe/2021SpringGroup6/pull/278/commits/b5f5a9441d3c5f4d84a6795d14193b86e84b8f6f)
  * [add newly added fields duration and acceptWithoutApproval](https://github.com/bounswe/2021SpringGroup6/pull/278/commits/8b90e3d98802d87929effbc633c7012b162d1d49)
  * [delete spectator from additional property and add it as an audience](https://github.com/bounswe/2021SpringGroup6/pull/278/commits/1a40ecdd33291053b4558f92c85e8b74987aac72)
  * [add interested users field](https://github.com/bounswe/2021SpringGroup6/pull/278/commits/b51f3b28d291603aa76354e85702565b94a867e3)
  * [return identifier for spectators, participants etc](https://github.com/bounswe/2021SpringGroup6/pull/278/commits/7e492b8e4990e46f08ffe4f702126efa5d7f2c92)
* I have started implementing Activity Stream DB model and addition of data into it in related endpoints.(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/279))
  * [db model is created and block, follow and create event adds data into it.](https://github.com/bounswe/2021SpringGroup6/pull/279/commits/295138f4329df64b45c81b56b67272e165c1ec7f)
* I have started implementing Get Activity Stream Endpoint.(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/280))
  * [get activity stream endpoint without unittests](https://github.com/bounswe/2021SpringGroup6/pull/280/commits/491207fe79f60c9141c55a7bf6786dd405be8cca)
  * [tests are added](https://github.com/bounswe/2021SpringGroup6/pull/280/commits/41d90515729880780d1ae9a6c35c9a4d9d23e18e)
# Week Starting on 08.12.2021
* I have started implementing filter/search events.(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/293))
  * [tests and filter functionality are implemented](https://github.com/bounswe/2021SpringGroup6/pull/293/commits)
  * [return events ordered by start date](https://github.com/bounswe/2021SpringGroup6/pull/293/commits/610ee38a6c92133c32634f4b4bd6fb55f4b17f67)
* I have started implementing delete event endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/301))
  * [tests and endpoint are added](https://github.com/bounswe/2021SpringGroup6/pull/301/commits/36eadf26e7a5af9a32b8e893ca90387aec3c0abf) 
* I have started implementing update event endpoint(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/306))
  * [update endpoint is added](https://github.com/bounswe/2021SpringGroup6/pull/306/commits/893aa513767d281f3f890b61ac299a8842025576) 
# Week Starting on 15.12.2021
* I fixed the bug in update event endpoint(Related commit is [here](https://github.com/bounswe/2021SpringGroup6/pull/349/commits/3e39a9667ba258fec34a04f5cef021e5e27faab6), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/349))
* I changed the get user endpoint so that users cannot see the user pages who blocked them (Related commit is [here](https://github.com/bounswe/2021SpringGroup6/pull/358/commits/a76225ad1a5849fd7e4c93a129338de260f517eb), related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/358))
* I have started implementing filter/search users.(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/359))
  * [search user](https://github.com/bounswe/2021SpringGroup6/pull/359/commits/73ff72319e3d14cd0646f103d5c23ddfd8af327f)
  * [search user and tests](https://github.com/bounswe/2021SpringGroup6/pull/359/commits/301f19a192f7941ed5ca5fa9d47373f3a7518234)
# Week Starting on 22.12.2021
* I have started implementing sort functionality to event search endpoint (Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/396))
  * [sort event](https://github.com/bounswe/2021SpringGroup6/pull/396/commits)
* I have started implementing notification functionality (Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/397))
  * [notification is implemented](https://github.com/bounswe/2021SpringGroup6/pull/397/commits/ec0e2f3bfef6f85f0e8fc8944b86dd7bf615351d)
  * [helper function for notification is added](https://github.com/bounswe/2021SpringGroup6/pull/397/commits/fac65f4c78de4e1390e74a24c089c8bafa036907)
  * [tests are added](https://github.com/bounswe/2021SpringGroup6/pull/397/commits/9e72ffd06901a357c87dca0989fbe696a76b0787)
  * [bugs related to naming are fixed](https://github.com/bounswe/2021SpringGroup6/pull/397/commits/5982e35f6c58131a75e343663673e67d52f72fb1)
  * [remaining time notification is added](https://github.com/bounswe/2021SpringGroup6/pull/397/commits/fa9a57a9be6ea73bcb6f3c28cbecc92efb92a8bc)
  * [spectator capacity full notification is added](https://github.com/bounswe/2021SpringGroup6/pull/397/commits/8dfd6ef023a7b73077ad9ebb8ae3a9cf2444c133)
* I have started implementing recommendation functionality(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/409))
  * [recommendation endpoint and tests](https://github.com/bounswe/2021SpringGroup6/pull/409/commits/4e0c2de4eda8a9176d9aa2602db89b7cd9acb4cc)
  * [filter passed events](https://github.com/bounswe/2021SpringGroup6/pull/409/commits/636c0424add3bfcac810fa29ed3cd4c839aa60bb)
* I have started implementing filtering activity stream(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/421))
  * [filter activities](https://github.com/bounswe/2021SpringGroup6/pull/421/commits/c994763f4374e836ac7a5ff7984ff88f38191d65)
* I have added more visibility options(Related commits are below, related PR is [here](https://github.com/bounswe/2021SpringGroup6/pull/426))
  * [add visibility options](https://github.com/bounswe/2021SpringGroup6/pull/426/commits/8bdd452ee39250599728c7e628a6f8a29315fd30)
</details>
<details>
  <summary>CmpE 352</summary>

# Week 1

**Date:** 27.03.2021  
**Task:** Communication Plan  
**Details:** I created a Wiki Page for our Communication Plan.  
**Duration:** 20 minutes  
**Type of Work:** Documentation  


**Date:** 27.03.2021  
**Task:** Discovering different Github Repositories  
**Details:** I searched for different kinds of Github Repositories to get some intuitions to make repositories easily understandable and also comprehensive.  
**Duration:** 1 hour  
**Type of Work:** Research and Learning  


**Date:** 28.03.2021  
**Task:** Creating a Personal Wiki Page  
**Details:** Firstly I created an issue for this and then I created my personal Wiki Page.  
**Duration:** 25 minutes  
**Type of Work:** Documentation  


**Date:** 28.03.2021  
**Task:** Learning Git  
**Details:** I watched the Git For Ages 4 And Up video and then looked at the tutorial on git-scm.com  
**Duration:** 2 hours  
**Type of Work:** Research and Learning  

# Week 2

**Date:** 03.04.2021  
**Task:** Documenting Non-Functional Requirements  
**Details:** I started to write non-functional requirements by writing the ones that we talked about during the meeting and also did some research about what else can be added.
**Duration:** 30 minutes  
**Type of Work:** Documentation 

**Date:** 05.04.2021  
**Task:** Analyzing Related Projects  
**Details:** I looked at the related projects and listed some common and missing features  
**Duration:** 30 minutes   
**Type of Work:** Research and Documentation 

**Date:** 06.04.2021  
**Task:** Glossary Contribution   
**Details:** I extracted the terms that should be explained in our Glossary from the Non-Functionalities part of the Requirements  
**Duration:** 30 minutes  
**Type of Work:** Documentation  

# Week 3

**Date:** 07.04.2021  
**Task:** Filling out answers to some of the questions that were asked to the customer  
**Details:** I wrote the answers to some of the questions that we asked during the meeting and also I added small details to the non-functional part of the requirements.  
**Duration:** 20 minutes  
**Type of Work:** Documentation 


# Week 4

**Date:** 14.04.2021   
**Task:** Filling out answers to some of the questions that were asked to the customer   
**Details:** I wrote the answers to some of the questions that we asked via an email.   
**Duration:** 20 minutes   
**Type of Work:** Documentation  


**Date:** 14.04.2021   
**Task:** Creating User Scenario Template  
**Details:** I created a Scenario template so that all of our scenarios are consistent.  
**Duration:** 15 minutes   
**Type of Work:** Documentation  

**Date:** 14.04.2021    
**Task:** Beginning the User Block Scenario   
**Details:** I started to write the user block scenario and finished all parts except Acceptance Criteria  
**Duration:** 1 hour  
**Type of Work:** Documentation  

**Date:** 15.04.2021    
**Task:** User Block Scenario   
**Details:** I finished the acceptance criteria part of the user block scenario and adjusted our requirements.  It can be found [here](https://github.com/bounswe/2021SpringGroup6/wiki/User-Block-Scenario)    
**Duration:** 20 minutes  
**Type of Work:** Documentation  

**Date:** 15.04.2021    
**Task:** User Block Scenario 2  
**Details:** I created another user block scenario from a perspective of the blocked user. It can be found [here](https://github.com/bounswe/2021SpringGroup6/wiki/User-Block-Scenario-2)    
**Duration:** 20 minutes  
**Type of Work:** Documentation  

**Date:** 15.04.2021     
**Task:** Mockup for a user block scenario  
**Details:** I started creating some mockups for user block scenario. It can be seen [here](https://github.com/bounswe/2021SpringGroup6/wiki/User-Block-Website-Mockup-1)      
**Duration:** 45 minutes   
**Type of Work:** Documentation   


**Date:** 17.04.2021     
**Task:** User Block Scenario  
**Details:** I made small modifications on user block scenarios and created a new small one.   
**Duration:** 15 minutes   
**Type of Work:** Documentation   

**Date:** 17.04.2021     
**Task:** Customer Meeting   
**Details:** We met with our customer and went over our requirements, scenarios, and mockups. Also, we got some feedback to improve our work.    
**Duration:** 120 minutes   
**Type of Work:** Learning and Getting Feedback


**Date:** 18.04.2021     
**Task:** User Block Scenario  
**Details:** I completed the web mockup part of user block scenario 1,2 and 3. [The second one](https://github.com/bounswe/2021SpringGroup6/wiki/User-Block-Website-Mockup-2) and [The third one](https://github.com/bounswe/2021SpringGroup6/wiki/User-Block-Website-Mockup-3).     
**Duration:** 30 minutes   
**Type of Work:** Documentation   

# Week 5

**Date:** 20.04.2021     
**Task:** Group Meeting    
**Details:** We discussed about our class diagram. Meeting note can be found [here](https://github.com/bounswe/2021SpringGroup6/wiki/Group-Meeting-5.1)    
**Duration:** 120 minutes    
**Type of Work:** Documentation    

**Date:** 22.04.2021     
**Task:** Group Meeting    
**Details:** We finished the class diagram and discussed about the use case diagram. Meeting note can be found [here](https://github.com/bounswe/2021SpringGroup6/wiki/Group-Meeting-5.2)    
**Duration:** 120 minutes    
**Type of Work:** Documentation   

**Date:** 24.04.2021     
**Task:** Group Meeting     
**Details:** We finished the use case diagram and assigned the tasks related to sequence diagrams. Meeting note can be found [here](https://github.com/bounswe/2021SpringGroup6/wiki/Group-Meeting-5.3)    
**Duration:** 120 minutes    
**Type of Work:** Documentation  


**Date:** 25.04.2021     
**Task:** Creating User Block Sequence Diagram   
**Details:** I created a sequence diagram for blocking a user based on our class diagram and use case diagram. The issue can be found [here](https://github.com/bounswe/2021SpringGroup6/issues/38)     
**Duration:** 30 minutes    
**Type of Work:** Documentation    

**Date:** 26.04.2021     
**Task:** Customer Meeting   
**Details:** We met with our customer and went over our UML class diagram, use case diagrams, and also some sequence diagrams. We got some feedbacks to improve our work and will implement these this week.     
**Duration:** 60 minutes   
**Type of Work:** Learning and Getting Feedback


# Week 6

**Date:** 27.04.2021     
**Task:** Group Meeting    
**Details:** We made some modifications on use case and class diagram based on the feedback from our customer. Meeting note can be found [here](https://github.com/bounswe/2021SpringGroup6/wiki/Group-Meeting-6)     
**Duration:** 120 minutes     
**Type of Work:** Documentation   

**Date:** 28.04.2021      
**Task:** Class diagram   
**Details:** I added some functions into our class diagram.    
**Duration:** 30 minutes    
**Type of Work:** Documentation   

**Date:** 29.04.2021     
**Task:** Class diagram   
**Details:** I added the relationships between classes   
**Duration:** 60 minutes    
**Type of Work:** Documentation  


# Week 7

**Date:** 06.05.2021     
**Task:** Tools Evaluation   
**Details:** I created a document to express the tools that we use and their evaluation   
**Duration:** 30 minutes    
**Type of Work:** Documentation 


# Week 9

**Date:** 23.05.2021     
**Task:** Flask Learning  
**Details:** I started learning Flask framework from [here](https://www.tutorialspoint.com/flask/index.htm) and wrote some code in order to practice and understand it better.   
**Duration:** 1.5 hours    
**Type of Work:** Learning 

**Date:** 24.05.2021     
**Task:** Flask Learning  
**Details:** I continued learning Flask framework from [here](https://www.tutorialspoint.com/flask/index.htm).   
**Duration:** 1.5 hours    
**Type of Work:** Learning 

**Date:** 26.05.2021     
**Task:** REST API 
**Details:** I searched for REST API and understood what it actually means.    
**Duration:** 1 hour    
**Type of Work:** Learning 

**Date:** 29.05.2021     
**Task:** Research on Bitcoin Price API   
**Details:** I searched for an API that provides a way to get the current Bitcoin Price and I found [this](https://www.coinapi.io/). I read their API documentation and wrote code to get the Bitcoin Price to use in our API.    
**Duration:** 1.5 hours    
**Type of Work:** Research 


# Week 10
**Date:** 01.06.2021     
**Task:** Creating Post Endpoint for Badge     
**Details:** I start coding about the post endpoint for Badge. I created the model, view, and endpoint itself.   
**Duration:** 2 hours    
**Type of Work:** Development 

**Date:** 05.06.2021     
**Task:** Post Endpoint for Badge    
**Details:** I finished this endpoint with its front-end part. Only unit test is remaining.    
**Duration:** 2 hours    
**Type of Work:** Development 

**Date:** 06.06.2021     
**Task:** Docker Study    
**Details:** I watched the PS videos related to Docker and made some trials      
**Duration:** 2.5 hours    
**Type of Work:** Learning 

**Date:** 07.06.2021     
**Task:** Post Endpoint unit-test    
**Details:** I wrote unit-tests for posting a badge. Also, I added some comments to the code.    
**Duration:** 2.5 hours    
**Type of Work:** Development 

# Week 11
**Date:** 08.06.2021     
**Task:** Get Endpoint for point of a badge   
**Details:** I wrote an endpoint to get point of a badge given its name. Additionally, I fixed some bugs on my previous endpoints(Response code was wrong). Additionally, I added swagger docs for both endpoints. Also, I added a front-end page for get endpoint.
**Duration:** 3 hours    
**Type of Work:** Development 

**Date:** 08.06.2021     
**Task:** Merging Codes and Dockerization 
**Details:** We merged some codes to master branch. Then, we tested current final version of our program.Afterwards, we dockerize our program.
**Duration:** 2 hours    
**Type of Work:** Development 

**Date:** 08.06.2021       
**Task:** Code Documentation   
**Details:** I wrote the documentations for the codes that I wrote(post badge and get badge point by name)     
**Duration:** 2 hours      
**Type of Work:** Documentation  

**Date:** 08.06.2021     
**Task:** AWS Research   
**Details:** I researched about how to deploy an application into AWS servers and tried to deploy it. Resources :https://www.youtube.com/watch?v=zs3tyVgiBQQ, https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html     
**Duration:** 2 hours     
**Type of Work:** Learning 

**Date:** 09.06.2021       
**Task:** Milestone Report Contribution  
**Details:** I continued writing the documentations and their explanations. Also, I added the Screenshots of my screens. Additionally, I wrote evaluation of tools part of the milestone. Also, I added my contributions part for the milestone report
**Duration:** 4 hours      
**Type of Work:** Documentation

**Date:** 09.06.2021       
**Task:** Individual Milestone Report  
**Details:** I wrote the API part of my individual report.   
**Duration:** 2 hours      
**Type of Work:** Documentation

**Date:** 09.06.2021       
**Task:** Merging codes and fixing small bugs. Deployment to AWS 
**Details:** We merge all of the PRs, afterwards we fixed the small bugs and deployed our application to AWS.
**Duration:** 2 hours      
**Type of Work:** Development  

**Date:** 10.06.2021       
**Task:** Individual Milestone Report  
**Details:** I finished my individual report.   
**Duration:** 2 hours      
**Type of Work:** Documentation


**Date:** 10.06.2021       
**Task:** Group Milestone Report  
**Details:** I finished my part of the group report   
**Duration:** 1 hour        
**Type of Work:** Documentation

**Date:** 10.06.2021       
**Task:** Deployment and Bug Fixing     
**Details:** I helped my teammates to fix some bugs and also deployed our code when the code changes several times   
**Duration:** 1 hour        
**Type of Work:** Development   
</details>