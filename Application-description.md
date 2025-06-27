# Introduction

The Tucano Typing platform is a web-based application designed to help users practice and improve their typing skills. The platform consists of a frontend user interface and a backend service that work together to deliver a comprehensive typing test experience.

# Core Functionality

**User Interaction (Frontend)**: Users interact with a clean interface to select a typing test. During the test, every keystroke is captured with a precise timestamp, creating a "fingerprint" of the user's typing pattern. The frontend is also responsible for displaying the final performance metrics and a scoreboard.

**Text Generation and Data Processing (Backend)**: The backend dynamically generates text of a desired length for the typing tests using AI. Upon completion of a test, it receives the detailed fingerprint data from the frontend, analyzes it to calculate key performance metrics, and stores both the raw data and the calculated metrics.

**Performance Metrics**: The primary metrics calculated are typing speed, measured in words per minute (WPM), and accuracy.

# Authentication and Data Privacy

**Authentication**: User authentication is handled through Google OAuth, ensuring a secure and straightforward login process.

**User Control and Privacy**: Users have control over the privacy of their data. They can choose to make their results public or private. If a user opts for privacy, their data will be displayed anonymously on the public scoreboard, a setting managed by the backend.

# Database Structure

The application's database will feature three main tables:

**Users Table**: To store user information for authentication and profile management.

**Pressed Keys Fingerprints Table**: To log each individual keystroke with its corresponding timestamp (timestamp, pressed_key).

**Metrics Table**: To store the results of each typing test, including speed (wpm), accuracy, and the timestamp of when the metrics were calculated.


***


Tucano typing is a platform where the use can practice typing.

The project is composed of a frontend application and a backend application.

The fronend application is the interface the user interacts with.
The backend applicaiton will provide the text the use is typing and praticing with.
The backend application will also store data of the typing tests from the user.

In the frontend application the user will choose one type of typing tests.
The user will be redirected to a page where the test will be displayed.
In this new page, the frontend application will request the backend service the text for the typing test.
In the backend, the AI generates a text with the desired length.
In the frontend application, every keyboard key pressed by the user will generate a fingerprint with the key and the timestamp.
At the end of the typing test, an array with the fingerprints will be generated. The whole data will be forwarded to the backend service.
The backend service will analyse the data and provide the metrics for the user.
The backend will also store the data with the metrics in the database.

At this point, two tables are necessary:
- pressed keys fingerprints table 
    - timestamp
    - presed key
- metrics table: 
    - speed (wpm)
    - accuracy 
    - timestamp (when the metrics were calculated)

The applicaiton as whole needs authentication, which will be implemented with google oauth.
Another table will be necessary (Users table).

In the frontend another page will display a scoreboard.

The user will be able to control if their data is public or private. When he decided to have the data private, the scoreboard will present the data in anonymous way since the backend service.