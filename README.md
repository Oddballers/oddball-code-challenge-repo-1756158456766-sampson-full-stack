# oddball-code-challenge-repo-1756158456766-sampson-full-stack

# Coding Challenge

## Problem Description
Hello Bryce! Welcome to your coding challenge for the Full Stack Engineer position at Wilcore. In this challenge, you will demonstrate your skills in building a simple form application using React for the front-end and Ruby on Rails for the back-end. The application will allow users to submit their information, and you will implement data validation, create reusable components, and connect to a REST API.

## Requirements
1. **Front-end (React)**
   - Create a form that collects user information, including name, email, and phone number.
   - Implement client-side validation to ensure that all fields are filled out and that the email is in the correct format.
   - Utilize reusable components for input fields and buttons.
   - Ensure the form is compliant with accessibility best practices (e.g., using appropriate ARIA attributes).

2. **Back-end (Ruby on Rails)**
   - Create a Rails API that accepts form submissions and stores the data in a database.
   - Implement validation on the server-side to ensure data integrity.
   - Create endpoints for submitting the form and retrieving all submissions.
   - Ensure the API is secured and follows RESTful practices.

3. **Deployment**
   - Use a simple CI/CD pipeline to demonstrate how you could deploy the application to a cloud platform (e.g., AWS).

## Technical Specifications
- **Front-end**: React (version 16 or higher), JavaScript (ES6+)
- **Back-end**: Ruby on Rails (version 5 or higher), PostgreSQL for the database
- **Tools**: Git for version control, npm or yarn for package management
- **Accessibility**: Follow WCAG and Section 508 guidelines

## Evaluation Criteria
- Code Quality: Is the code clean, well-organized, and follows best practices?
- Functionality: Does the application meet the requirements? Are all features implemented?
- Accessibility: Is the application compliant with accessibility standards?
- Testing: Are there any automated tests provided for the front-end and back-end?
- Deployment: Is the CI/CD pipeline functional and well-documented?

## Submission Instructions
1. Fork the provided GitHub repository (link to be provided).
2. Clone your forked repository to your local machine.
3. Implement the requirements outlined above.
4. Ensure that all tests pass and that your application runs correctly.
5. Commit your changes and push them to your repository.
6. Submit a pull request to the original repository and include a README with instructions on how to run your application.

## Starter Code Files
Below are the starter code files to help you get started. Note that there are some bugs in the code that you will need to identify and fix.

### Frontend: `src/Form.js`
```javascript
import React, { useState } from 'react';

const Form = () => {
    const [formData, setFormData] = useState({
        name: '',
        email: '',
        phone: ''
    });

    const handleChange = (e) => {
        setFormData({
            ...formData,
            [e.target.name]: e.target.value
        });
    };

    const handleSubmit = (e) => {
        e.preventDefault();
        if (formData.name === '' || formData.email === '' || formData.phone === '') {
            alert("All fields are required!");
            return;
        }
        // Add email validation
        fetch('/api/submit', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(formData),
        })
        .then(response => response.json())
        .then(data => {
            console.log('Success:', data);
        })
        .catch((error) => {
            console.error('Error:', error);
        });
    };

    return (
        <form onSubmit={handleSubmit}>
            <input type="text" name="name" placeholder="Name" onChange={handleChange} />
            <input type="email" name="email" placeholder="Email" onChange={handleChange} />
            <input type="tel" name="phone" placeholder="Phone" onChange={handleChange} />
            <button type="submit">Submit</button>
        </form>
    );
};

export default Form;
```

### Backend: `app/controllers/submissions_controller.rb`
```ruby
class SubmissionsController < ApplicationController
    def create
        @submission = Submission.new(submission_params)
        if @submission.save
            render json: @submission, status: :created
        else
            render json: @submission.errors, status: :unprocessable_entity
        end
    end

    def index
        @submissions = Submission.all
        render json: @submissions
    end

    private

    def submission_params
        params.require(:submission).permit(:name, :email, :phone)
    end
end
```

### Database Migration: `db/migrate/xxxxxx_create_submissions.rb`
```ruby
class CreateSubmissions < ActiveRecord::Migration[6.0]
    def change
        create_table :submissions do |t|
            t.string :name
            t.string :email
            t.string :phone

            t.timestamps
        end
    end
end
```

Good luck, Bryce! We look forward to seeing your solution.