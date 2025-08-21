# form-validation

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Validation</title>
</head>

<style>
.namevalidation, 
.emailvalidation{
font-size: 10px;
color: red;
display: none;
}

</style>


<body>

<!-- form -->

<fieldset>
<legend> <h1>Information Form</h1></legend>

<form action="" id="f" name="f">

    <div>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" onblur="FormValidation.namevalidation()">
    <div class="namevalidation">please provide a valid name (at least 4 words).</div>
    </div>
    <br>


    <div>
    <label for="email">Email:</label>
    <input type="text" id="email" name="email" onblur="FormValidation.emailvalidation()">
    <div class="emailvalidation">please provide a valid email.</div>
    </div>
    <br>


<div>
<label for="city">City:</label>
    <select name="city" id="city">
        <option value="Dhaka">Dhaka</option>
        <option value="Khulna">Khulna</option>
        <option value="Chattogram">Chattogram</option>
        <option value="Rajshashi">Rajshashi</option>
    </select>
    
</div>
<br> 

<div class="radio_btn">
<label for="gender">Gender:</label>
<input type="radio" name="gender" id="Male" value="Male" class="gender_option" onclick="FormValidation.gendervalidation()"><label for="Male">Male</label>
<input type="radio" name="gender" id="Female" value="Female"  class="gender_option" onclick="FormValidation.gendervalidation()"><label for="Female">Female</label>
<div id="error" style="color: red;"></div>
</div>
<br>

<div class="checkbox">
    <label for="subject">Subject:</label>
    <input type="checkbox" value="Bangla" id="Bangla" name="subject">Bangla
    <input type="checkbox" value="English" id="English" name="subject">English
    <input type="checkbox" value="ICT" id="ICT" name="subject">ICT
    <input type="checkbox" value="Math" id="Math" name="subject">Math

</div>
<br>


<div>
<label for="comment">Comment</label>
<textarea id="comment" name="comment"></textarea>
</div>
<br>

<div>
<input type="submit" style="background-color: green;" required onclick="FormValidation.formSubmit()"/>
</div>
<br>  
    
</form>
</fieldset>



<!-- java script -->

<script>

class FormValidation{

    static formSubmit(){
    let form=document.getElementById("f");
    form.addEventListener("submit", function(e){
        e.preventDefault();


    let name = document.getElementById("name").value;
    let email = document.getElementById("email").value;
    let city = document.getElementById("city").value;
    let comment = document.getElementById("comment").value;



    let selectedGender = "";
    let selectedSubject = "";


    let gender = document.getElementsByName("gender");
    let subject = document.getElementsByName("subject");


    Array.from(gender).forEach((g) => {
        if (g.checked) {
          selectedGender += g.value;
        }
      });

    
    Array.from(subject).forEach((s) => {
        if (s.checked) {
          selectedSubject += s.value + " ";
        }
      });


    let w = open("", "_blank", "width=500,height=400");
      w.document.write(`<h4>Name:${name}</h4>`);
      w.document.write(`<p>Email:${email}</p>`);
      w.document.write(`<p>City:${city}</p>`);
      w.document.write(`<p>Gender:${selectedGender}</p>`);
      w.document.write(`<p>Subject:${selectedSubject}</p>`);
      w.document.write(`<p>Commment:${comment}</p>`);
      w.document.write(`<button onclick="self.close()">close</button>`);
      w.document.write(`<button onclick="print()">Print</button>`);


    });

    }


static namevalidation() {
        let name = document.getElementById("name").value;
        let pattern = /^[a-zA-Z]{4,6}$/;
        let nametest = pattern.test(name);
        if (nametest) {
          document.getElementById("name").style.border = "1px solid green";
           document.getElementsByClassName("namevalidation")[0].style.display =
            "none";
        } else {
          document.getElementsByClassName("namevalidation")[0].style.display =
            "block";
         document.getElementById("name").style.border = "1px solid red";
        }
 }


static emailvalidation(){
    
      let mail = document.getElementById("email");
        mail.addEventListener("blur", function () {
        let emailPattern = /^[a-zA-Z0-9_]{3,}[@][a-z]{3,}[.][a-z]{2,}$/;

        if(emailPattern.test(this.value)){
           document.getElementById("email").style.border = "1px solid green";
           document.getElementsByClassName("emailvalidation")[0].style.display =
            "none";
        }else{
           document.getElementsByClassName("emailvalidation")[0].style.display =
            "block";
             document.getElementById("email").style.border = "1px solid red";
        }
      });
  }


  static gendervalidation(){
    let gender=document.querySelectorAll(".radio_btn .gender_option");
    let error=document.getElementById("error");

    let selected= false;
    gender.forEach(input=>{
        if(input.checked){
            selected=true;

        }
    });

    if (!selected){
        error.textContent="please select your gender";    
    } else {
    error.textContent="";
        
    }
  }




}

</script>

<!-- call back  -->
<script>

FormValidation.formSubmit();
FormValidation.emailvalidation();
FormValidation.gendervalidation();


</script>
    





    
</body>
</html>
