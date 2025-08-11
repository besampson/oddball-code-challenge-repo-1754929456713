# oddball-code-challenge-repo-1754929456713

```markdown
# Coding Challenge

## Problem Description
As a Fullstack Engineer at Wilcore, you will be tasked with building a dynamic form submission system for VA.gov. Your challenge is to create a simple form that allows users to input their personal information and submit it to a mock API endpoint. The form should validate inputs, display error messages for invalid data, and ensure that all data is compliant with accessibility standards.

## Requirements
- Build a React application that includes:
  - A form with the following fields:
    - First Name (required)
    - Last Name (required)
    - Email Address (required, must be a valid email format)
    - Phone Number (optional, must be a valid format)
  - On form submission:
    - Validate all fields and show error messages for invalid inputs.
    - If all inputs are valid, send the data to a mock API (you can use `jsonplaceholder.typicode.com/posts` or create a local mock API).
    - Display a success message upon successful submission.
- Implement unit tests for your form validation and submission logic.
- Ensure that your form is accessible and meets WCAG standards.

## Technical Specifications
- Use React (functional components and hooks).
- Use CSS for styling the form (you may use any CSS framework like Bootstrap or Tailwind).
- Use a mock API to simulate data submission.
- Include error handling for API responses.
- Follow best practices for React and accessibility.

## Evaluation Criteria
- **Functionality**: Does the form work as expected? Are all validations correctly implemented?
- **Code Quality**: Is the code clean, well-structured, and easy to read? Are appropriate comments included?
- **Accessibility**: Does the form meet accessibility standards? Are all form elements accessible via keyboard?
- **Testing**: Are there sufficient unit tests? Do they cover the key functionality of the form?
- **User Experience**: Is the form user-friendly and visually appealing?

## Submission Instructions
- Fork this repository and clone it to your local machine.
- Implement the solution according to the requirements.
- Push your code to your forked repository.
- Create a pull request to submit your solution.
- Include a README file that explains your design choices, how to run your application, and any other relevant information.

## Starter Code
You can start with the following files, which contain some intentional bugs to test your debugging skills:

### `App.js`
```javascript
import React, { useState } from 'react';

function App() {
  const [formData, setFormData] = useState({
    firstName: '',
    lastName: '',
    email: '',
    phone: ''
  });

  const [errors, setErrors] = useState({});
  const [successMessage, setSuccessMessage] = useState('');

  const validate = () => {
    const newErrors = {};
    if (!formData.firstName) newErrors.firstName = "First name is required";
    if (!formData.lastName) newErrors.lastName = "Last name is required";
    if (!formData.email.includes('@')) newErrors.email = "Email must be valid";
    // Phone validation can be added here

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    if (validate()) {
      fetch('https://jsonplaceholder.typicode.com/posts', {
        method: 'POST',
        body: JSON.stringify(formData),
        headers: {
          'Content-Type': 'application/json'
        }
      }).then(response => {
        if (response.ok) {
          setSuccessMessage('Form submitted successfully!');
        } else {
          throw new Error('Network response was not okay');
        }
      }).catch(error => {
        console.error('There was a problem with your submission:', error);
      });
    }
  };

  return (
    <div>
      <h1>Dynamic Form Submission</h1>
      <form onSubmit={handleSubmit}>
        <input type="text" placeholder="First Name" value={formData.firstName} onChange={(e) => setFormData({ ...formData, firstName: e.target.value })} />
        {errors.firstName && <span>{errors.firstName}</span>}
        <input type="text" placeholder="Last Name" value={formData.lastName} onChange={(e) => setFormData({ ...formData, lastName: e.target.value })} />
        {errors.lastName && <span>{errors.lastName}</span>}
        <input type="email" placeholder="Email" value={formData.email} onChange={(e) => setFormData({ ...formData, email: e.target.value })} />
        {errors.email && <span>{errors.email}</span>}
        <input type="text" placeholder="Phone Number" value={formData.phone} onChange={(e) => setFormData({ ...formData, phone: e.target.value })} />
        <button type="submit">Submit</button>
      </form>
      {successMessage && <h2>{successMessage}</h2>}
    </div>
  );
}

export default App;
```

### `index.css`
```css
body {
  font-family: Arial, sans-serif;
}

form {
  display: flex;
  flex-direction: column;
  width: 300px;
  margin: auto;
}

input {
  margin: 5px 0;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

span {
  color: red;
}

button {
  padding: 10px;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #218838;
}
```

### `package.json`
```json
{
  "name": "dynamic-form",
  "version": "1.0.0",
  "description": "A simple dynamic form for submission",
  "main": "index.js",
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "dependencies": {
    "react": "^17.0.2",
    "react-dom": "^17.0.2",
    "react-scripts": "4.0.3"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

Happy coding!
``` 

This challenge is designed to assess the user's ability to implement a fullstack solution using React and ensure adherence to best practices in coding, accessibility, and testing, all while addressing some of the stated needs in the job description. The starter code includes intentional bugs to encourage debugging skills.