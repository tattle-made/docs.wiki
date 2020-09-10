
### Sprint Ending 4th September 2020

***
  **Build a high quality Sharechat dataset**
* We annotated 2000 Sharechat posts for 7 categories with moderate to excellent inter-annotator agreement. 
* The annotated dataset will be released later along with details about the sampling strategy, categories and methodology.

**Data science**
* We have started sharing weekly data insights in the form of data visualisations on our public channels. These show evolving trends and viral content (including some viral misinformation) on Indian social media and chat apps.
GitHub commit - https://github.com/tattle-made/data-experiments/blob/master/eda_insights_templates.ipynb

* We worked on a simple realtime search engine that can be used to index audio, video and images. There are a spectrum of search needs in the misinformation domain but the need to identify exact duplicates of images, videos and audios and the ability to retrieve metadata associated with them forms the bulk of the challenge. We’ve fine tuned our simple search project as a standalone repo and added documentation for it here - https://github.com/tattle-made/simple-rt-search


**Engaging Everyday Chat App Users in Verification**
* We finalized our illustrations for the app. A sneak peek here : 

![khoj_app_english](https://github.com/tattle-made/docs/blob/master/assets/khoj_app_english.png?&s=20)
![khoj_app_hindi](https://github.com/tattle-made/docs/blob/master/assets/khoj_app_hindi.png?&s=20)

<img src="https://github.com/tattle-made/docs/blob/master/assets/khoj_app_english.png alt="Khoj english" width="500">
<img src="https://github.com/tattle-made/docs/blob/master/assets/khoj_app_hindi.png alt="Khoj hindi" width="500">

<img src="https://github.com/tattle-made/docs/blob/master/assets/submission_1.png" alt="Submission" width="500">


***

***

### Sprint Ending 21st August 2020

***

 **Build a high quality Sharechat dataset**
  * We expanded the Sharechat scraper’s scope to include tag creation dates, unique tag identifiers, reported/rejected post counts and verified account status. This allows deeper analysis of temporal trends, influencer generated content and the platform’s approach to content curation within News / Politics / Health related content tags.
  * We deployed a ‘virality scraper’ that tracks the likes, shares and views of fresh Sharechat posts from day 0 to day 5 of their lifespan and will provide insights into the life cycle of posts containing misinformation. For instance, this scraper would let us identify content that goes viral in 24 hrs.

 **Engaging Every-Day Chat App Users in Verification**
* Search plays a crucial role in reducing manual effort across different aspects of fact checking. Using Elasticsearch we are able to search across different textual fields across our app - user query, community response, metadata etc. [Youtube Demo](https://youtu.be/7v_9pEysRkU)
* We used [Appbaseio](https://appbase.io/) to prototype quickly and efficiently.

***

***


### Sprint Ending 7th August 2020
  
***
  **Stabilize Infrastructure**
   * Archive server ReplicaSet has been deployed successfully on the k8s dev cluster, with a single redis pod
   * With this, all the primary PoCs for Kubernetes are completed, and the basic streamlined deployment pipeline is in place
   * We stumbled upon a strange bug wrt redis deployment that hasn’t been fixed yet. Details [here](https://github.com/tattle-made/docs/issues/1#issuecomment-668053533).
   * We’ve setup Sematex to monitor our app logs and infrastructure health. This enables us to debug deployed software in real time and builds the foundation for optimizing the resources taken up by our software. 
   * Monitoring of the ShareChat Scraper has been implemented in the Sematext app

![Sematext](https://github.com/tattle-made/docs/blob/master/assets/sematext.png?&s=50)

  **Engaging Every-Day Chat App Users in Verification**
   * Further progress was made on the Community Response section of the app. We have great support for showing responses of the following type - text, image, url. 

<img src="https://github.com/tattle-made/docs/blob/master/assets/khoj_wip.png" alt="Khoj WIP" width="500">

   * The query submission page underwent a visual design revamp. Usability concerns regarding the “Choose from screenshot” and “Use Recently Copied Text” persist and are up for feedback.

<img src="https://github.com/tattle-made/docs/blob/master/assets/submission_1.png" alt="Submission" width="500">

  * Corresponding to this is the Community UI that lets any verified member of the community answer user queries coming from khoj users. [Youtube Demo](https://youtu.be/YVrLCKNf15c)
   The section of interest is the Response section that lets us respond to a user with text, image and a url of an article. We are opening up the community UI for a closed pilot. If you would like to join and be part of a community which responds to queries regarding whatsapp messages/misinformation for uncles and aunties around the country, ping us.

  * We have added the following illustrations in the onboarding screens for the Khoj App. They are still undergoing modifications

![onboarding_1](https://github.com/tattle-made/docs/blob/master/assets/onboarding_1.png)
![onboarding_2](https://github.com/tattle-made/docs/blob/master/assets/onboarding_2.png)

  **Create a High Quality WhatsApp Dataset**
  * The WhatsApp data dump contains user phone numbers that we dont want to store in our database. We have implemented a technique to obfuscate phone numbers in a way that retains privacy but also allows so basic analysis 

  **Build a high quality Sharechat dataset**
   * We have integrated duplicate detection into our scraping cron jobs and are now archiving 5k unique posts per day. We have started tracking the sources of the duplicates to help improve our scraper targeting.
   * We are storing HTML previews of the daily scraped posts for the convenience of journalists, researchers and anyone else who’d like to work with our data. These include media thumbnails and metadata in a tabular format.


***

***
### Sprint Ending 24th July 2020

***
  **Stabilize Infrastructure**
   * Kubernetes was configured to trigger from Github actions
   * Sharechat Scraper Service now gets built, uploaded, and deployed to 2 k8s replica pods on commit
   * SCS cron job is deployed and tested (awaiting testing for re-deployment with static Docker image tag)
   * SCS REST server CICD on k8s is implemented and tested
   * Khoj API is deployed and CICD on k8s is implemented and tested
   * You can see the Github workflow files for the ShareChat scraper REST API and Khoj API [here](https://github.com/tattle-made/sharechat-scraper/blob/master/.github/workflows/staging-deploy.yml) and [here](https://github.com/tattle-made/khoj/blob/master/.github/workflows/staging-deploy.yml)

  **Engaging Every-Day Chat App Users in Verification**
   * We’re exploring different ways to engage users of the Khoj android app. The app now supports showing multiple type of community response. Here in the image you see a red box that we are calling the “summary_card”, that summarizes the query and response in a shareable byte. You also see a feedback section in the image that lets a user tell us if they are happy with our response.

<img src="https://github.com/tattle-made/docs/blob/master/assets/khoj_ui.png" alt="Khoj UI" width="500">


   * Introducing Ruhi Maasi
We have been using this stakeholder internally as a stand in for the WhatsApp user we want to get to eventually. We now have a visual representation of her that we plan to use in our product illustration

<img src="https://github.com/tattle-made/docs/blob/master/assets/ruhi_massi.png" alt="Ruhi Masi" width="300">

  **Create a High Quality WhatsApp Dataset**
   * The WhatsApp scraper community UI now enables users to moderate scraped WhatsApp messages. This include deleting useless messages, tagging them. [Youtube Demo](https://www.youtube.com/watch?v=CE34PukkAEI)

  **Build a high quality ShareChat dataset**
   * We now have over 200k unique ShareChat posts along with their metadata in our database. This includes images, videos and text from tags related to Politics, Health and Patriotism in Hindi, Marathi, Bengali and Rajasthani.

  **Content Relevance Pipeline**
   * We have completed building a multimodal machine learning pipeline that can classify if a piece of multilingual multimedia is relevant to the Tattle archive with ~80% accuracy. Relevant is defined as that which could be potential misinformation or is of historical value. This will help us triage new data we collect from WhatsApp and other sources.
