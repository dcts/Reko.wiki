# Custom HTTP requests with javascript

### In your VIEW
encode the autheticity token
```html
<!-- yourpage.html.erb -->
<input id="auth" type="hidden" value="<%= session[:_csrf_token] %>">
```

### In your JS
```js
// grab the encoded authenticity token
const authenticityToken = document.getElementById("auth").value;

// send custom Post Request
const sendPostRequest = () => {
  const xhr = new XMLHttpRequest();
  
  // whenever the request gets a response the .onload() function gets triggered
  // its like an event listener
  xhr.onload = function () {    
  };

  // DATA TO SEND
  const toSend = {
    authenticity_token: authenticityToken,
    feedback: {
      content: TODO
    }
  };
  xhr.open("POST", "/feedbacks");
  xhr.setRequestHeader("Content-type", "application/json");
  xhr.send(JSON.stringify(toSend));
  // console.log("POST request send with data: ");
  // console.log(toSend);
};
```

### In your controller
```ruby
# feedbacks_controller.rb
def create
  # now you can acces the send data and process it!
  params[:feedback][:content] 
end
```
