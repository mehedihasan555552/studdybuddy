<p align="center">
  <img src="docs/images/banner.png" width="100%" alt="StudyBuddy: find people who are studying the same thing as you. A study room is open in a browser window, with the room list on a phone in front of it.">
</p>

<h1 align="center">StudyBuddy</h1>

<p align="center">
  A Django web app where people open study rooms by topic, work through problems together, and find others who are learning the same thing.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9-3f4156?style=flat-square&logo=python&logoColor=71c6dd&labelColor=2d2d39" alt="Python 3.9">
  <img src="https://img.shields.io/badge/Django-3.2-3f4156?style=flat-square&logo=django&logoColor=71c6dd&labelColor=2d2d39" alt="Django 3.2">
  <img src="https://img.shields.io/badge/SQLite-3-3f4156?style=flat-square&logo=sqlite&logoColor=71c6dd&labelColor=2d2d39" alt="SQLite 3">
  <img src="https://img.shields.io/badge/Front_end-HTML%2C_CSS%2C_JS-3f4156?style=flat-square&logo=html5&logoColor=71c6dd&labelColor=2d2d39" alt="Front end: HTML, CSS and JavaScript">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3f4156?style=flat-square&labelColor=2d2d39" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#demo">Demo</a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="#run-it-locally">Run it locally</a>
</p>

## About

Studying alone makes it easy to get stuck and hard to keep going. StudyBuddy gives every subject its own rooms: pick a topic, open a room that is working on it, and reply.

There is no separate step for joining. The first message you post adds you to the room's participants, and it appears in the activity feed on the home page, where other people can find the conversation.

## Demo

<p align="center">
  <img src="docs/images/demo.gif" width="100%" alt="Sofia opens the Python Club room, answers a question about generators, and is added to the participant list, which goes from 3 to 4 people. The new message then appears at the top of the activity feed.">
</p>

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/home.png" alt="Home page with a list of topics, study room cards and a recent activity column">
      <p><b>Home feed.</b> Topics, rooms and the newest messages side by side.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/room.png" alt="A study room called Building a REST API with Django, with its messages and four participants">
      <p><b>Study room.</b> The conversation and who is in it. Only the host sees the edit and delete icons.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/search.png" alt="Search results for the word data, showing two matching rooms">
      <p><b>Search.</b> Looks through topics, room names and descriptions.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/topics.png" alt="List of all topics with the number of rooms in each">
      <p><b>Topics.</b> Every topic, with the number of rooms in each.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/profile.png" alt="Profile page with an avatar, a bio, hosted rooms and recent messages">
      <p><b>Profile.</b> A short bio, the rooms someone hosts and what they have posted.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/edit-profile.png" alt="Form for changing avatar, name, username, email and bio">
      <p><b>Edit profile.</b> Change your avatar, name, username, email and bio.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/create-room.png" alt="Form for creating a room with a topic, a name and a description">
      <p><b>Create a room.</b> Reuse a topic or type a new one.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/login.png" alt="Log in form with email and password fields">
      <p><b>Log in.</b> Accounts use an email address and password.</p>
    </td>
  </tr>
</table>

**On a phone.** The side columns fold away, and buttons for topics and recent activity take their place.

<p align="center">
  <img src="docs/images/mobile.png" width="100%" alt="The home page, a study room and the topic list on three phones">
</p>

<sub>The people and messages in these images are made-up demo data.</sub>

## Features

- **Study rooms.** Create a room with a topic, a name and a description. Existing topics are suggested as you type, and a new one is created if nothing fits.
- **Joining by replying.** Your first message in a room adds you to its participants.
- **Search.** One search box covers topics, room names and descriptions. The topics page has its own search.
- **Activity feed.** The newest messages sit beside the room list, each linking back to its room. Choosing a topic filters both.
- **Accounts.** Sign up with an email address. Django's password validators turn away weak passwords.
- **Profiles.** Upload an avatar, write a bio, and see the rooms and messages of anyone on the site.
- **Responsive layout.** Three columns on a desktop, one on a phone.

The host and author rules below are enforced on the server, not just hidden in the page:

| Action | Visitor | Member |
| --- | :---: | :---: |
| Browse rooms, topics and activity | Yes | Yes |
| Create rooms, post messages, view profiles | No | Yes |
| Edit or delete a room | No | Host only |
| Delete a message | No | Author only |

## How it works

StudyBuddy is a server-rendered Django project with a single app, `base`. Each page or action is one view function.

```mermaid
flowchart LR
    browser([Browser]) -->|request| urls[urls.py]
    urls --> views[views.py]
    views <-->|read and save| models[models.py]
    models <--> db[(SQLite)]
    views -->|data| templates[Templates]
    templates -->|HTML page| browser

    classDef step fill:#3f4156,stroke:#71c6dd,stroke-width:1.5px,color:#ffffff
    classDef edge fill:#71c6dd,stroke:#3f4156,stroke-width:1.5px,color:#2d2d39
    class urls,views,models,templates step
    class browser,db edge
```

### Data model

```mermaid
erDiagram
    USER |o--o{ ROOM : hosts
    USER }o--o{ ROOM : "participates in"
    TOPIC |o--o{ ROOM : groups
    ROOM ||--o{ MESSAGE : contains
    USER ||--o{ MESSAGE : writes

    USER {
        string email UK "used to log in"
        string username UK
        string name
        text bio
        image avatar
    }
    TOPIC {
        string name
    }
    ROOM {
        string name
        text description
        datetime created
        datetime updated
    }
    MESSAGE {
        text body
        datetime created
        datetime updated
    }
```

### Where to look in the code

| What | Where |
| --- | --- |
| Custom user model that logs in by email | `User` in [`base/models.py`](base/models.py) |
| Search across three fields with `Q` objects | `index` in [`base/views.py`](base/views.py) |
| Replying adds you to the participants | `room` in [`base/views.py`](base/views.py) |
| Topics created on demand with `get_or_create` | `createRoom` and `updateRoom` in [`base/views.py`](base/views.py) |
| Host-only and author-only checks | `updateRoom`, `deleteRoom` and `deleteMessage` in [`base/views.py`](base/views.py) |
| Avatar uploads | `UserForm` in [`base/forms.py`](base/forms.py), `updateUser` in [`base/views.py`](base/views.py) |

<details>
<summary><b>All routes</b></summary>
<br>

| Path | Page | Login needed |
| --- | --- | :---: |
| `/` | Home feed, filtered with `?q=` | No |
| `/topics/` | All topics, filtered with `?q=` | No |
| `/activity/` | Recent messages from every room | No |
| `/room/<id>/` | A study room | To post |
| `/register/` | Sign up | No |
| `/login/` and `/logout/` | Log in and out | No |
| `/profile/<id>/` | Someone's profile | Yes |
| `/update-user/` | Edit your own profile | Yes |
| `/create-room` | Create a room | Yes |
| `/update-room/<id>/` | Edit a room | Host |
| `/delete-room/<id>/` | Delete a room | Host |
| `/delete-message/<id>/` | Delete a message | Author |
| `/admin/` | Django admin for users, rooms, topics and messages | Admin |

</details>

<details>
<summary><b>Project structure</b></summary>
<br>

```text
studdybuddy/
├── base/                    The app
│   ├── models.py            User, Topic, Room and Message
│   ├── views.py             One function per page or action
│   ├── forms.py             Sign-up, room and profile forms
│   ├── urls.py              Routes
│   ├── admin.py             Models shown in the Django admin
│   └── templates/base/      Pages and shared partials
├── studybuddy/              Settings and root URLs
├── static/                  CSS, JavaScript, icons and uploaded avatars
├── docs/images/             Images used in this README
├── db.sqlite3               Sample database
├── manage.py
└── requirements.txt
```

</details>

## Run it locally

You need **Python 3.9**. The pinned packages date from 2021 and do not run on Python 3.12 or newer.

**1. Get the code**

```bash
git clone https://github.com/mehedihasan555552/studdybuddy.git
cd studdybuddy
```

**2. Create and activate a virtual environment**

macOS or Linux:

```bash
python3.9 -m venv venv
source venv/bin/activate
```

Windows:

```powershell
py -3.9 -m venv venv
venv\Scripts\activate
```

**3. Install the packages and start the server**

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open <http://127.0.0.1:8000> and sign up. The repository includes a small sample database, so a few rooms are already there.

**Optional: the admin site.** Create an admin account, then log in at <http://127.0.0.1:8000/admin/> with its email address:

```bash
python manage.py shell -c "from base.models import User; User.objects.create_superuser('admin', 'admin@example.com', 'choose-a-password')"
```

> [!NOTE]
> The settings are for local development. Before putting the app online, set a new `SECRET_KEY`, turn `DEBUG` off, fill in `ALLOWED_HOSTS` and move to a production database.

## Credits

Built by [Mehedi Hasan](https://github.com/mehedihasan555552). The stylesheet and logo come from [StudyBud](https://github.com/divanov11/StudyBud), the project from the [Python Django 7 Hour Course](https://youtu.be/PtQiiknWUcI) on Traversy Media.

## License

Released under the [MIT License](LICENSE).
