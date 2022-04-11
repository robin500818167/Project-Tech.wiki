## Socket.io
Socket io werkt zowel op de server-side als client-side. Hier laat ik zien wat er op de Client-side gedaan wordt.

### Variabelen
Eerst maak ik alle variabelen aan die ik later nodig heb. De eerste is om later de berichten te positioneren. Daarna komen er veel variabelen die elementen uit de html pakken door middel van id's en omzetten naar variabelen. Socket maakt connectie met socket.io.
````
const messageTypes = { LEFT: 'left', RIGHT: 'right', LOGIN: 'login' };
const chatWindow = document.getElementById('chat');
const messagesList = document.getElementById('messagesList');
const messageInput = document.getElementById('messageInput');
const sendBtn = document.getElementById('sendBtn');
let name = '';
const nameInput = document.getElementById('nameInput');
const loginBtn = document.getElementById('loginBtn');
const loginWindow = document.getElementById('login');
const messages = [];
var socket = io();
````
### Berichten
Hier worden de berichten gecheckt waar ze vandaan komen en worden daardoor ook gelijk gesorteerd.
````
socket.on('message', message => {
//Update type of message based on name
if (message.type !== messageTypes.LOGIN) {
  if (message.author === name) {
      message.type = messageTypes.RIGHT;
  } else {
      message.type = messageTypes.LEFT;
  }
}
messages.push(message);
displayMessages();
````

### Omgezet naar HTML
In het eerste deel wordt er in de html geplaatst wie zich toevoegd aan de chat. Daarna wordt de variabele van eerder van rechts en links bericht ook toegevoegd aan zijn eigen html element met juiste class.
````
createMessageHTML = message => {
if (message.type === messageTypes.LOGIN) {
  return `
      <p class="secondary-text mb-2">${
          message.author
      } deelt mee aan de chat...</p>
  `;
}
````
````
return `
<div class="message ${
  message.type === messageTypes.LEFT ? 'message-left' : 'message-right'
}">
  <div class="flex">
      <p class="flex-grow-1 message-author">${
          message.type === messageTypes.LEFT ? message.author : ''
      }</p>
  </div>
  <p class="message-content">${message.content}</p>
</div>
`;
};
````

### Toevoegen aan html
````
displayMessages = () => {
const messagesHTML = messages
  .map(message => createMessageHTML(message))
  .join('');
messagesList.innerHTML = messagesHTML;
};
````

### bericht input check
Hier wordt gecheckt of er wel een bericht mee gegeven is.
````
sendBtn.addEventListener('click', e => {
e.preventDefault();
if (!messageInput.value) {
  return console.log('Invalid input');
}
````

### Mee sturen wat het bericht bevat samen met schrijver van het bericht en vervolgens het leeg maken van input veldje
````
const message = {
  author: name,
  content: messageInput.value
};
sendMessage(message);

messageInput.value = '';
});
````

### Vult naam met alle info
````
name = nameInput.value;
sendMessage({ author: name, type: messageTypes.LOGIN });
````

### Switched tussen naam invullen en de chat zelf
````
loginWindow.classList.add('hidden');
chatWindow.classList.remove('hidden');
});
````

