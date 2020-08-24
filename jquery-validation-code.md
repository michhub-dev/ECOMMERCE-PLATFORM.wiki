# jquery code

$(document).ready(function(){
  $(function(){

    $("form[name='registration']").validate({

      rules: {

        name: "required",
        email: {
          required: true,
          email: true
        },
        password: {
          required: true,
          minlength: 5
        }
      
      },
      messages: {
        name: "please enter your name",
        email: "please enter a valid email address",
        password:{
          required: "please provide a password",
          minlength: "your password must be more than 6 characters"
        },
        
      },
      submitHandler: function(form){
        form.submit();
      }
  
    })
  })
})
