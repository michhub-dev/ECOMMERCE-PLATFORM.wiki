Welcome to the ECOMMERCE-PLATFORM wiki!

const name = document.querySelector("#name")
const email = document.querySelector("#email")
const password = document.querySelector("pwd")
const cpassword = document.querySelector("#cpwd")
const form = document.querySelector("#form")
const errorElement =document.querySelector("#error")


form.addEventListener("submit", (e) =>{
  let messages = []
  if (name.value === '' || name.value == null){
    messages.push('name is required')
  }

  if (password != cpassword){
    messages.push('password not match')
  }

  if(password.value.length <= 6){
     messages.push('password must be longer than 6 characters')
  }

  if(password.value.length === 'password'){
    messages.push('password cannot be password')
  }

  if(messages.length > 0){
    e.preventDefault()
    errorElement.innerText = messages.join(', ')
  }
 
})