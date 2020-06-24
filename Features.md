## Current Features
* [Chatten](https://github.com/Falicer/Datingapp_Team/wiki/Features#chatten).
* [Gifs sturen](https://github.com/Falicer/Datingapp_Team/wiki/Features#gifs-sturen).
* [Password hashing](https://github.com/Falicer/Datingapp_Team/wiki/Features#password-hashing).
* [Login/Registreren](https://github.com/Falicer/Datingapp_Team/wiki/Features#loginregistreren).

**Feature Requirements:**
- **Log in & Register**
- **Matching**
- **User profiles**
- **Matching function** (Liking, Disliking)
- **API (for the GIF's)**
- **Database for storing the messages**
- **GIF's overview/grid**<br>
- **Search GIF with search term(s)**
- **Chat form**
  - Send GIF button
  - Send image button
  - Text input for sending normal messages
  - Use camera option
- **([I/O?](https://techterms.com/definition/io#:~:text=I%2FO,will%20appear%20on%20the%20screen.))**


---

## MoSCoW
> **M**ust have, **S**hould have, **C**ould have, **W**on't have

The MoSCoW method is used for getting your priorities straight. There are lots of "requirements" you could imagine for a feature, but not all can or should be developed. With the MoSCoW method you divide your features into categories that help you prioritise them in a right order.

### Must have(s)
- **User accounts**<br>

- **API (for the GIF's)**<br>
To make it possible for users to send GIF's you don't want to manually select as many GIF's as you can and store them, you use an API. This why we need to look for an API from which we can retrieve GIF's. The API we are going to use is the [Giphy API](https://developers.giphy.com/); also used by Tinder.

- **Database for storing the messages**<br>
There is no point in making a chat feature without storing the messages; thus we need to use a database. This is most likely going to be [MongoDB](https://www.mongodb.com/cloud/atlas/lp/try2?utm_source=google&utm_campaign=gs_emea_netherlands_search_brand_atlas_desktop&utm_term=mongodb&utm_medium=cpc_paid_search&utm_ad=e&gclid=EAIaIQobChMIsdHzi7no6QIVwp13Ch3GlAYkEAAYASAAEgIq8fD_BwE)

- **Chat form**
  - **Send GIF button**
  - **Text input for sending normal messages**

- **GIF's overview/grid**<br>
We need a way to show the GIF's so the users can pick and send one. This overview will display by default the most popular GIF's.
---

### Should have(s)
- **Search GIF with search term(s)**<br>

---

### Could have(s)
- **I/O**<br>
I/O will make the chat more response. This means that when you send a message, the other will receive it in real time (without having to refresh the page).

- **Chat form**
  - **Send image button**<br>For sending static images stored on the user' device. 

---

### Won't have(s)
- **Use camera option**<br>This is not necessary but something you could imagine being added. It's a won't have because this isn't snapchat.