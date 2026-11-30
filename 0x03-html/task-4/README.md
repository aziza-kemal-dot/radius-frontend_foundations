Task 4: Accessible HTML Registration Forms

1. Registration Form

I created a registration form for Buna & Beyond Café in "website/register.html".

The form uses:

- `action="/submit"` to specify where registration data is sent.
- `method="post"` to send form data in the request body.
- Labels connected to their inputs using "for" and "id".
- Fieldsets and legends to group related information.

2. Form Validation

I used HTML validation attributes:

- "required": makes a field compulsory.
- "minlength" and "maxlength": control text length.
- "type="email"": checks email format.
- "min" and "max": restrict number and date values.
- "pattern": checks the username format.
- "title": explains the username pattern.

The username must contain 4 to 16 letters or numbers. The password must contain at least 8 characters.

3. Form Controls

The registration form includes:

- Text, email, telephone, date and number inputs.
- Radio buttons for choosing an activity.
- Checkboxes for additional preferences and agreement.
- A dropdown list with four visit types.
- A textarea for additional messages.
- Submit and Reset buttons.

4. GET and POST Methods

The registration form uses POST because it sends registration information in the request body.

The search form uses GET because it sends search information through the URL.

For example, searching for coffee may produce a URL like:

"/search?q=coffee"

5. Button Types

- "type="submit"" submits the form.
- "type="reset"" clears the form and restores its initial values.
- A button without an explicit type inside a form may behave as a submit button, so specifying the type is important.

6. Form Testing Results

I tested the form using browser validation and dummy information.

Test| Expected result| Result
Empty full name| Submission blocked| Passed
Invalid email| Email error shown| Passed
Username with 3 characters| Pattern validation| Passed
Username containing @| Pattern validation| Passed
Password shorter than 8 characters| Submission blocked| Passed
No activity selected| Submission blocked| Passed
Agreement unchecked| Submission blocked| Passed
11 guests| Number validation| Passed

All 8 tests worked correctly.

7. Client-Side and Server-Side Validation

HTML validation checks information in the browser before submission. However, server-side validation is also necessary because browser validation can be bypassed.

The "/submit" and "/search" endpoints are examples. A working server must be created to process the submitted information.

8. What I Learned

I learned how to create accessible HTML forms, group related fields, use different input types, apply validation attributes, and understand the difference between GET and POST methods.
