<h1>
  <span class="headline">MEN Project Kickoff: Idea & Data Brainstorming</span>
  <span class="subhead">Example: Job Application Tracker</span>
</h1>

This is another example of a completed brainstorming worksheet.

## 1. Brainstorm Project Ideas

- Idea 1: Job application tracker
- Idea 2: Personal study planner
- Idea 3: Community events platform

## 2. Choose a Project

**What is your application about?**

CareerTrack is an application that helps people organize their job applications and interviews.

**Who would use your application?**

Job seekers in Bahrain, especially recent graduates who are applying to several companies at the same time.

**What problem does your application solve, or what does it help users accomplish?**

When applying for multiple jobs, it can be difficult to remember which companies you have applied to, the status of each application, and when your interviews are scheduled.

CareerTrack keeps all this information in one place.

**What are three things users should be able to do in your application?**

- Record new job applications.
- Track the status of their applications.
- Record upcoming interviews and interview notes.

## 3. Brainstorm Your Data

### Your First Additional Schema

**What type of information will this schema represent?**

Application — information about a job that the user has applied for.

**What details do you need to store?**

- companyName — String
- jobTitle — String
- jobDescription — String
- jobPostingUrl — String
- applicationDate — Date
- status — String
- notes — String
- owner — ObjectId (reference to a User)
- interviews — Array of embedded Interview documents

The status should have a limited set of possible values:

- Applied
- Interviewing
- Offer Received
- Rejected
- Withdrawn

### Your Second Additional Schema

**What type of information will this schema represent?**

Interview — information about an interview related to a job application.

I think this schema could be embedded inside the Application schema because an interview belongs to a specific job application.

**What details do you need to store?**

- interviewDate — Date
- interviewerName — String
- location — String
- interviewType — String
- isCompleted — Boolean
- notes — String

The interview type could be limited to:

- Phone
- Online
- In Person

## 4. Think About Your User Schema

**What additional information, if any, would you like to store about your users?**

- displayName — String
- profileImage — String
- desiredJobTitle — String

I would keep the existing authentication fields from the MEN Auth Template.

### User Roles (Optional)

**Would your application benefit from different user roles?**

No. Everyone using my application is a job seeker, so I don't think I need different roles.

Each user should only have access to their own job applications.

## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**

Application

**Describe the relationship in a sentence.**

Each job application belongs to the user who created it.

A user can have many job applications.

## 6. Think About Functionality and Permissions

**Which model will have full CRUD functionality?**

Application

- Create a job application.
- View job applications.
- Update a job application.
- Delete a job application.

**How will users interact with the information stored using your other schema?**

Users will be able to add interviews to their job applications and view them on the application's details page.

The interviews will be stored inside the corresponding Application document.

**What actions should require a user to be signed in?**

Users must be signed in to:

- View their job applications.
- Create, update or delete applications.
- Add or view interviews.

**Should users be allowed to edit or delete information created by other users?**

No. Job applications and interview notes should be private. Users should only be able to view, edit or delete their own information.

## 7. Choose a Visual Theme

**Which style would suit your application?**

Modern, minimal and professional.

I want the application to feel like a productivity dashboard.

**What colors would you like to use?**

- Navy blue
- Light gray
- White
- Teal

I would also like to use different colored badges to represent application statuses.

**Are there any websites or applications that inspire you?**

Notion and Trello.

## 8. Explore Stretch Goals

**Are there any additional features or APIs you would be interested in exploring?**

- An AI helper that generates practice interview questions based on a job description.
- A maps API that displays the location of an interview.
- A dashboard that shows how many applications have resulted in interviews or offers.
- Interview reminders.

**How would these features benefit your application's users?**

They would help users prepare for interviews, find interview locations, track their progress and remember important appointments.

## 9. Start Thinking About User Stories

1. As a job seeker, I want to record my job applications so that I can remember which companies I have applied to.
2. As a job seeker, I want to update the status of my applications so that I can track my progress.
3. As a job seeker, I want to record upcoming interviews so that I can keep track of important appointments.

## Before Our Project Planning Session

- [x] Chosen a project idea.
- [x] Identified my target users.
- [x] Identified my two additional schemas and their potential fields.
- [x] Considered whether to customize the User schema.
- [x] Identified a relationship with the User schema.
- [x] Identified which model will have full CRUD functionality.
- [x] Decided how my other schema will be used.
- [x] Considered a visual theme.
- [x] Brainstormed potential stretch goals.
- [x] Written three potential user stories.
