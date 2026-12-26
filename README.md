#   PranSheba: Smart Veterinary Care 
## Team members  
Fatema Tuj Johora Lamiya  
ID No.: 00724105101107  
Email: lamiyakhan708@gmail.com  
Role:  

Sumaya Rahman Ornee  
ID No.: 00724105101110  
Email:sumaya.cse.00724105101110@aust.edu    
Role:  

Sanjida Islam  
ID No.: 00724105101125  
Email: sanjida.cse.00724105101125@aust.edu  
Role:  


Prachi Paul  
ID No.: 00724105101131  
Email: prachi.cse.00724105101131@aust.edu  
Role:  

## 1. Project Overview  
### 1.1 Project Title  
PranSheba: Smart Veterinary Care is a centralized digital animal healthcare platform designed to bring essential veterinary support and animal-care information together through a single website. It will help pet and livestock owners manage animal information, keep basic health records, request veterinary support, and find related animal-care services.  
### 1.2 Objective  
Many animal owners face difficulties finding veterinary services, arranging appointments, keeping medical records, tracking vaccinations, and locating suitable care facilities. PranSheba aims to make these activities more organized and accessible through one platform.
The primary objective is to connect animal owners with veterinary support while helping them maintain important information about their animals. The initial development will prioritize the essential functions: user authentication, animal profile management, medical records, vaccination tracking, veterinary appointment requests, and a lost-and-found facility. Additional services may be developed if time and team capacity allow.
### 1.3 Target Audience  
The primary target audience includes pet owners and livestock owners who need accessible veterinary support and an organized way to maintain animal-related information. Veterinarians may use the platform to receive and manage appointment requests. Other users may browse lost-and-found posts. If the optional service modules are implemented, grooming providers and customers interested in animal-care products may also use the platform.  

## 2. Technology Stack  
The proposed system will use a separate frontend and backend architecture. The frontend will communicate with the Laravel backend through RESTful API endpoints.
### 2.1 Backend  

Laravel will be used for server-side application logic, request handling, validation, authentication, authorization, and API development. The backend will be implemented using PHP.
### 2.2 Frontend  

React with TypeScript will be used to build reusable and interactive user-interface components. HTML and CSS will provide page structure and styling.
### 2.3 Database  

A relational database will be used to store user accounts, animal profiles, medical records, vaccination records, appointment requests, and other project data. The specific database management system will be selected according to the course requirements and instructor's guidance.
### 2.4 Rendering Method  

The project will use Client-Side Rendering (CSR). The browser will load the React application, and the frontend will communicate with the Laravel backend through API requests when data is retrieved or submitted.
### 2.5 Authentication Technology  

Laravel Sanctum is proposed for authentication between the React single-page application and Laravel backend. For a first-party SPA setup, Sanctum can use secure cookie-based session authentication with CSRF protection. Passwords will be securely hashed, and role-based access control will restrict users to the functions permitted for their roles.  

## 3. Project Type, Features and Impact
### 3.1 Project Type
PranSheba is primarily a Social Impact & Civic Technology Application because it aims to improve access to animal healthcare, promote responsible animal ownership, and support animal welfare. It also relates to a Productivity System by helping users organize animal profiles and health information. If the optional shop and service-provider modules are implemented, the project will also support small businesses and professionals.
### 3.2 Core Features (Must-Have)
The following features define the minimum viable version of PranSheba and will receive priority during development:  

* #### User Authentication and Account Management:
Users can register, log in, log out, and access the platform according to their assigned role.
* #### Animal Registration and Profile Management:
Users can create, view, update, and delete their own pet or livestock profiles, including name, animal type, breed, age, and other relevant details.
* #### Medical Records Management:
Users can add, view, and maintain an animal's medical history and treatment information.
* #### Vaccination Tracking:
Users can record and review vaccination details and relevant dates for their animals.
* #### Veterinary Appointment Requests:
Users can view basic veterinary information and submit appointment requests. The system can display and update request status.
* #### Lost and Found:
Users can publish, view, update, and remove posts about missing or found animals, subject to permissions.
### 3.3 Additional Features (If Time Allows)  

The following features are planned as optional extensions. They will be considered after the core functionalities are completed and tested. Their inclusion will depend on the remaining development time and the team's capacity.  

* #### Home Veterinary Service Requests:
Allow users to submit requests for veterinary visits at home.
* #### Pet Grooming Services:
Display grooming service information and allow users to submit service requests.
* #### Pet Care Shop:
Display animal-care products with basic product details. A full e-commerce checkout and online payment system are not part of the initial scope.
* #### Service Provider Dashboard:
Allow participating veterinarians or service providers to view and manage relevant requests, if time permits.
### 3.4  PranSheba Website Help Assistant  

PranSheba will include a lightweight, website-specific AI-assisted help assistant as an exclusive feature, subject to available time and API access. Its main purpose will be to guide users in navigating the website and understanding how to use its available features.  

The assistant may answer questions such as:  

* How can I create an account?
 * How do I add or update an animal profile?
* Where can I view medical and vaccination records?
* How can I submit or check an appointment request?
* How can I create a lost-and-found post?
  
The assistant's scope will be limited to PranSheba website information and usage guidance. It will not diagnose animal illnesses, recommend medicines, prescribe treatment, or replace a qualified veterinarian. If a user asks for medical assessment, the assistant will advise them to contact a veterinary professional. If external AI API integration is not feasible, a predefined FAQ/help assistant may be used as a simpler fallback.  

### 3.5 Business Model and Earning Opportunities 

The initial version will focus on essential animal-care management and appointment requests. If the optional modules are implemented, potential earning opportunities may include service charges for home veterinary visits, grooming service fees, and revenue from pet-care product sales. These are proposed future business opportunities rather than guaranteed features of the minimum viable version.  

### 3.6 Social Impact 

PranSheba aims to make animal-care information easier to organize and veterinary support easier to request. Medical records and vaccination tracking can help owners maintain useful health information over time. The lost-and-found facility may help owners and members of the community share information about missing animals. Overall, the platform aims to encourage responsible animal care and greater awareness of animal welfare.  
## 4. UI Design  


We will prepare a sample design of the website using Figma or a similar tool. It will show the main pages, such as registration, login, dashboard, animal profiles, medical records, vaccination details, appointment requests, and lost-and-found posts. We may also show the optional features in the design.  


Figma / UI Design Link: [https://www.figma.com/file/TCGyavPaiJQ43H8TOb7zZ0/PranSheba]  
## 5. Project Milestones  

### Milestone 1:  
* Planning, Design and Foundation
* Finalize requirements and define the minimum viable project scope.
* Create the mock UI design in Figma.
* Set up the Laravel backend, React frontend, and the selected database system database.
* Implement registration, login, logout, and basic role-based access.
* Implement animal registration and profile management.
### Milestone 2:  
* Core Functionality Development
* Implement medical record management.
* Implement vaccination tracking.
* Develop veterinary appointment request functionality.
* Develop the lost-and-found module.
* Connect the React frontend with the Laravel API for the core modules.
* Test the main Create, Read, Update, and Delete operations.
### Milestone 3:  
* Enhancement, Testing and Finalization
* Add the website-specific AI help assistant or FAQ fallback, if feasible.
* Develop optional home veterinary, grooming, and pet shop modules if time allows.
* Complete integration and role/permission checks.
* Perform functional testing, validation, and bug fixing.
* Prepare project documentation and README.md.
* Deploy or demonstrate the completed project.
  
## 6. Project Features and Technical Functionality  

### 6.1 User Authentication and Authorization  

Laravel Sanctum is proposed for first-party SPA authentication between React and Laravel. The system will include registration, login, logout, secure password hashing, session/token handling as appropriate to the SPA configuration, and CSRF protection. Role-based access control will distinguish animal owners, veterinarians, and administrators where those roles are implemented. Users will only be allowed to access or modify records permitted by their role.  

### 6.2 CRUD Operations for Specific Data  

* Animal Profiles: Create, Read, Update, and Delete animal profiles owned by the authenticated user.
* Medical Records: Create, Read, Update, and Delete medical records, subject to authorization.
* Vaccination Records: Create, Read, Update, and Delete vaccination records.
* Appointment Requests: Create appointment requests, view request details, and update request status for authorized users.
* Lost-and-Found Posts: Create, Read, Update, and Delete posts, subject to ownership and administrator permissions.
  
CRUD operations for optional modules, such as products and grooming services, will be implemented only if those modules are included in the final development scope.  



### 6.3 Approximate API Endpoints  

The following REST-style endpoints are proposed for the core modules. The final routes, HTTP methods, and authorization rules may be refined during implementation.

#### Authentication  

POST /api/register — create a user account.
POST /api/login — authenticate a user.  
POST /api/logout — end the authenticated session.  

#### Animal Profiles  

GET /api/animals — list animals accessible to the authenticated user.
POST /api/animals — create an animal profile.  
GET /api/animals/{id} — retrieve an animal profile.  
PUT/PATCH /api/animals/{id} — update an animal profile.  
DELETE /api/animals/{id} — delete an animal profile when permitted.  

#### Medical Records  

GET /api/animals/{id}/medical-records — list medical records for an animal.  
POST /api/animals/{id}/medical-records — add a medical record.  
PUT/PATCH /api/medical-records/{id} — update a medical record.  
DELETE /api/medical-records/{id} — delete a medical record when permitted.  

#### Vaccination Records  

GET /api/animals/{id}/vaccinations — list vaccination records.  
POST /api/animals/{id}/vaccinations — add a vaccination record.  
PUT/PATCH /api/vaccinations/{id} — update a vaccination record.  
DELETE /api/vaccinations/{id} — delete a vaccination record when permitted.  

#### Veterinary Appointments  

GET /api/appointments — list appointment requests accessible to the user.  
POST /api/appointments — submit an appointment request.  
GET /api/appointments/{id} — view an appointment request.  
PATCH /api/appointments/{id}/status — update request status for an authorized user.  

#### Lost and Found  

GET /api/lost-found — list lost-and-found posts.  
POST /api/lost-found — create a post.  
PUT/PATCH /api/lost-found/{id} — update a post.  
DELETE /api/lost-found/{id} — delete a post when permitted.  

### 6.4 Optional API Endpoints  

We will use these endpoints only if we have time to build the optional features.  
POST /api/home-visits — submit a home veterinary visit request.  
GET /api/grooming — view grooming services.  
POST /api/grooming/requests — submit a grooming request.  
GET /api/products — view pet-care products.  
GET /api/products/{id} — view product details.  

### 6.5 AI Help Assistant Endpoint  

If we add the AI help assistant, the frontend will send questions to POST /api/assistant/chat. The backend will return answers about using the website, either through an AI service or a prepared FAQ. The assistant will not give medical advice about animals.











