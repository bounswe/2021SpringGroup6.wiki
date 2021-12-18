# 6-12 Dec   
* Finish Event Page   

I did the last part of event page in this week. I also debug some parts of the website.   

Duration: 3 hours   

##
* Display Activity Stream       

After finishing the event page, I decided to work on activity stream. Actually, this was not in our plan. I was added by TAs, and nobody took the responsibility. So, I searched for a nice way to display it. At that point I need to say that we decided to use react-bootstrap. However, our teammates did not feel comfortable with it and used other libraries. While searching, I could not find a proper component on react-bootstrap. So, I used a component that I found at Material UI. I fetched data from the backend, parsed it through items and displayed them with an array. I learned many things during this process such as configuring external library’s components via css or source code, and loading activity info progressively.
I also designed extra logos to integrate into the activity stream. You can see them in my pull request.    
Issue: https://github.com/bounswe/2021SpringGroup6/issues/328     
PR: https://github.com/bounswe/2021SpringGroup6/pull/329    

Duration: 6 hours    

##
* Create View Profile Page

After implementing 4 pages, I had some time. I decided to do some quick developments in our code so that we would have more features to display on milestone presentations. I copied the profile page’s code and used it to implement “view profile page”. The reason I said “quick developments” is that I copied the code and modified it. It displays all the information, but I removed the update profile info button and disabled input components.   
Issue: https://github.com/bounswe/2021SpringGroup6/issues/332    
PR: https://github.com/bounswe/2021SpringGroup6/pull/331    

Duration: 1 hour

##
* Create Modify Event Page

Modifying the event page is another quick development. Actually it was not my responsibility, but I wanted to show more features. So, I copied the created event page and modified it. For example, I changed the endpoint and added event id to it. It’s important to note that the create event page was developed by Musa and he did it with class components instead of function components. So, I learned little about class components to do this job. However, I think Musa should have learned functional components and used them because class components are old fashioned.   
Issue: https://github.com/bounswe/2021SpringGroup6/issues/333     
PR: https://github.com/bounswe/2021SpringGroup6/pull/330 

Duration: 1 hour   


# 29 Nov - 5 Dec
* Create Event Settings Page   
 
I created event settings page. To do that, I modified the sidebar (it had some bugs), prepared a generic container for body part, and prepared reusable card components for events. After that, I fetched the data from the backend, put the list of cards to the container, and finally styled them so that they fill equal space. Because the event settings page is not limited to only showing the user’s events, I prepared a tab system. In that system, users can navigate through their events and the events that they interact with. To display the second tab, I used the same cards, wrapped them with parent cards and put them in order. Through this job, I learned about css display property. I learned many things about flex layout.   
Issue: https://github.com/bounswe/2021SpringGroup6/issues/295    
PR: https://github.com/bounswe/2021SpringGroup6/pull/297    

Duration: 12 hours   

##
* Display events that the user interacted with    

We divided event related work into parts and everybody picked some of them. I had the parts about displaying event info. To do that, I need a structure of the event page. So, I took responsibility and used the same structure of the event settings page. I prepared a tab system and put all three functionalities in one page: event information, participation information, discussion page.
I prepared an event information page and expected Salih to fill the participation page. Honestly, we did not communicate until Salih said to me that he did not understand how to do the job. After that, I noticed that he would not do any job, and I filled the event participation tab also. I put an extra button to the event info page, it shows up to only the creator and it redirects them to the modification page. I also put buttons on the participation page. They worked for participation information.   
Issue: https://github.com/bounswe/2021SpringGroup6/issues/296    
PR: https://github.com/bounswe/2021SpringGroup6/pull/297    

Duration: 12 hours   

##