## HTML FORMS --->  HTML Forms are used to collect information from users and submit that information to a server for processing.

 - An Html form is used to collect user input and send it to a serveer for processing. 

 - It is created using  the <form></form> element which contains the form control.

## Forms are commonly used in:

   - Login and registration pages.
   - Contact forms.
   - Job application forms.
   - Search forms.
   - Payment and checkout pages.
   - User profile forms.

   1. Form Tag – <form> ---> This element is the container for collecting user input.

      Synatax - 

        <form action="/submit" method="POST">
          <!-- Form elements -->
        </form>
    

    2. Input Tag – <input> ---> This element is used to collect different types of user data.

       -  It is a void element, meaning it does not require a closing tag.

       # Important input types

            Input type	    Purpose
        
            text	        Single-line text
            password	    Password input
            email	        Email address
            number	        Numeric input
            tel	            Telephone number
            date        	Date picker
            time	        Time picker
            radio	        Select one option
            checkbox        Select multiple options
            file	        Upload files
            color	        Color picker
            range	        Slider
            url	            Website URL
            search	        Search input
            hidden	        Hidden form value
            submit      	Submit button
            reset	        Reset form values
            button	        General button

         - Examples --> 
            
            # Text Input --> Single line text
            
             <input type="text" placeholder="Enter your name">
            
            # Password Input --> Password input

             <input type="password" placeholder="Enter password">

            # Email Input --> Email address

             <input type="email" placeholder="Enter email">

            # Number Input --> Numeric input

             <input type="number" min="1" max="100">

            # Telephone Input --> Telephone number

             <input type="tel" placeholder="Enter mobile number">



    3. Label Tag – <label> --> This tag defines a label for a form control.

        - It improves accessibility and allows users to click the label to focus or activate the associated input.

        ex:
            <label for="email">Email Address:</label>
            <input
                type="email"
                id="email"
                name="email"
            />

        - Note:
            - for in the label should match the input's id.
            - This creates an explicit association between the label and input.

 
    4. Radio Button --> Radio buttons allow users to select only one option from a group.
        
        Syntax - <input type="radio">

        ex:            
           <p>Select Gender:</p>
           <input type="radio" id="male" name="gender" value="male">
           <label for="male">Male</label>

           <input type="radio" id="female" name="gender" value="female">
           <label for="female">Female</label>

           <input type="radio" id="other" name="gender" value="other">
           <label for="other">Other</label>

    Note - Radio buttons in the same group must share the same name attribute to ensure only one option can be selected.

    5. Checkbox --> Checkboxes allow users to select multiple options independently.

        Syntax - <input type="checkbox">

        EX:    
           <p>Select Skills:</p>

           <input type="checkbox" id="html" name="skills" value="HTML">
           <label for="html">HTML</label>

           <input type="checkbox" id="css" name="skills" value="CSS">
           <label for="css">CSS</label>

           <input type="checkbox" id="react" name="skills" value="React">
           <label for="react">React</label>

    6. Textarea --> The textarea element is used to collect multiple lines of text.

        Syntax - <textarea>

        ex:
            <label for="message">Message:</label>
            <textarea
                id="message"
                name="message"
                rows="5"
                cols="30"
                placeholder="Enter your message">
            </textarea>

       ## Important attributes:
           - rows – Specifies visible text rows.
           - cols – Specifies visible character width.
           - placeholder – Displays a hint.
           - maxlength – Specifies maximum character count.
           - required – Makes the field mandatory. 

       Note - Difference: <input type="text"> is generally used for single-line input,
              whereas <textarea> is used for multi-line input.

    7. Select and Option – Dropdown 

       - <select> element creates a dropdown list, 
       - <option> defines its available choices.

       ex: 
        <label for="city">Select City:</label>
        <select id="city" name="city">
           <option value="">Choose City</option>
           <option value="bhubaneswar">Bhubaneswar</option>
           <option value="hyderabad">Hyderabad</option>
           <option value="bangalore">Bangalore</option>
        </select>

        ## Important select attributes

        Attribute	Purpose

        multiple	Allows multiple selections
        required	Makes selection mandatory
        disabled	Disables dropdown
        selected	Preselects an option
        size	    Specifies visible options

    
    8. Button Tag --> The button element creates a clickable button.

        Syntax  - <button></button>

        ## There are three important button types:
            Type	Purpose

            submit	Submits the form
            reset	Resets form controls to their initial values
            button	General-purpose button; no default form action

        Ex: 
        <form>
           <input type="text" placeholder="Enter Name">
         
           <button type="submit">Submit</button>
         
           <button type="reset">Reset</button>
        
           <button type="button" onclick="alert('Hello!')">
            Click Me
           </button>
        </form>

    Note - A <button> inside a form defaults to type="submit" if no type is specified. Always specify the intended type.



### GET vs POST Methods ---> These are HTTP methods used when submitting form data.

 1. GET Method  
       
    - Sends form data through URL query parameters.
    - Data appears in the URL.
    - Suitable for search forms and filtering.
    - Can be bookmarked.
    - Not suitable for sensitive information.

    ex: 
        <form action="/search" method="GET">
           <input type="text" name="query">
           <button type="submit">Search</button>
        </form>

    query example - /search?query=react

 2. POST Method
    
    - Sends form data in the request body.
    - Data does not appear in the URL.
    - Commonly used for registration and login requests.
    - Suitable for submitting larger payloads.
    - HTTPS and proper server-side security are still required for sensitive information.

    ex: 
        <form action="/register" method="POST">
            <input type="text" name="username">
            <input type="password" name="password">
            <button type="submit">Register</button>
        </form>


### HTML Form Validation - HTML provides built-in validation attributes to validate user input without writing JavaScript.

```html
<form action="/submit" method="POST">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name" required>
  <br><br>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>
  <br><br>

  <button type="submit">Submit</button>
</form>
```