# Taxonomy

There is an annual **festival**.  
The festival is composed of multiple **shows**.  
Each show has an associated **location** and **acts**.  
Each **act** can have one or more **performances**, which are associated with **shows**.  
Each show has a number of **tickets** bought thru PayPal or by reserving with **passes**.  
All acts are either approved **submissions** or added directly as acts (such as the case with headliners) 

## Collections
- [Submissions](#submissions)
- [Acts](#acts)
- Shows
- Passes
### Submissions
#### Fields
The submission is a behemoth of an object that I will break down into sub-categories (Act Details, Location, etc.). Note that these categories don't exist in the DB, it's all just one massive flat object. 
##### Act Details
- `actName` The name of the act
- `domain` A "slug" automatically derived from the `actName` via [limax](https://github.com/lovell/limax). To be used for the URL on the public website to the page of the act would be `oobfest.com/acts/[domain]`, e.g. `oobfest.com/acts/channel-2`.
- `showType` The different types of shows OoB has
	- Improv
	- Sketch
	- Stand-Up
	- Podcast
	- Other
- `informalDescription` For applicants to describe what their show is to reviewers.
- `publicDescription` To become the bio section of a published act.
- `accolades` Press mentions, awards, etc. What is this for? It is not clear whether this information should be duplicated in the public bio section or not (it should be). 
##### Location
- `country` Two-character representation of what country they're from. Default is US.
- `city` 
- `state` What state they are from. If from US, should be two-letter representation (e.g. "TX"), otherwise can be a state, province or region. 
- `homeTheater` Optional parameter for what theater they're from / would like to publicize. (Should it also have a URL?)

In theory, this should be able to publish as 
> *[actName] from [homeTheater] in [city], [state], [country]*

For example, 
> *Channel 2*, from Austin, TX
> *Carmen* from The Nursery in London, UK
##### Personnel
- `primaryContactName`, `primaryContactEmail`,  `primaryContactPhone` Primary contact information for the submission. 
- `primaryContactRole` The role of the primary contact. Should be of type:
	- Performer
	- Crew
	- Director
	- Other
- `additionalMembers` Array of everyone else attending the festival. Note: we don't bother asking for everybody's phone number. 
	- `name`
	- `email`
	- `role` (Same role types as `primaryContactRole`)
##### Performance Needs
- `showLength` How many minutes the performers are asking for. Not shown to reviewers as it does not impact whether they can attend the festival or not, but the amount is not guaranteed for performers, either. 
- `specialNeeds` For tech, to know what is needed to make the show happen. E.g. "We need a microphone, two chairs and a piano". 
##### Media
- `photoUrl` On the application form the applicant will upload a photo to Imgur. Imgur will respond with a URL to the corresponding image. That URL is stored here!
- `videoUrl` Link to live performance for reviewers to judge submissions by
- `videoInfo` Information regarding the video for reviewers to know about, such as "skip to 10 minutes in" or "the password for access is 'swordfish'"
- `socialMedia` List of social media accounts, to publish on website
	- `socialMediaType`
		- Twitter
		- Facebook
		- Instagram
		- YouTube
		- Website
		- Other (We'll handle manually for publishing)
	- `socialMediaUrl` e.g. `instagram.com/channel2improv`
##### Availability
- `available` Array of what days the performers are available for the festival, e.g. `['tuesday', 'wednesday', 'thursday']`.
- `conflicts` An unformatted list of whatever conflicts the submission 
##### Payment
`payedFee`: A Boolean representing whether they payed the fee or not. 

### Acts
A subset of submissions become approved acts. While there is an overlap in fields between acts and submissions there are some that are added and dropped. 

In theory, all acts have shows and all shows have acts. Some acts, such as headliners, do not exist previously as submissions. 
#### Fields
##### From Submission
- `actName`
- `domain`
- `showType`
- `bio` (From `publicDescription`)
- `country`, `city`, `state`, `homeTheater`
- `primaryContactName`, etc. & `additionalMembers`
- `showLength` 
- `specialNeeds`
- `photoUrl`
- `socialMedia`
- `availability`
- `conflicts`
##### New
- `submissionId` The MongoDB object ID for the respective submission. This value can be null if there is no submission! 
- `isHeadliner` 
- `bioIsProofread` Before publishing user-submitted data, we want to verify that it looks okay. Most acts are fine, some require minor changes. 
- `shows` An array of IDs that point to associated **shows**. 
