<index.html>

<html lang="fr">

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Chat avec un Bot</title>



<style>



body{



\&#x20;   font-family: Arial, sans-serif;



\&#x20;   background:#f2f2f2;



\&#x20;   display:flex;



\&#x20;   justify-content:center;



\&#x20;   align-items:center;



\&#x20;   height:100vh;



\&#x20;   margin:0;



}







.chat{



\&#x20;   width:400px;



\&#x20;   background:white;



\&#x20;   border-radius:10px;



\&#x20;   box-shadow:0 0 10px rgba(0,0,0,.2);



\&#x20;   overflow:hidden;



}







.header{



\&#x20;   background:#4CAF50;



\&#x20;   color:white;



\&#x20;   padding:15px;



\&#x20;   text-align:center;



\&#x20;   font-size:20px;



}







.messages{



\&#x20;   height:350px;



\&#x20;   overflow-y:auto;



\&#x20;   padding:10px;



}







.msg{



\&#x20;   margin:8px 0;



\&#x20;   padding:10px;



\&#x20;   border-radius:8px;



\&#x20;   max-width:80%;



}







.user{



\&#x20;   background:#DCF8C6;



\&#x20;   margin-left:auto;



}







.bot{



\&#x20;   background:#EAEAEA;



}







.input-area{



\&#x20;   display:flex;



\&#x20;   border-top:1px solid #ccc;



}







input{



\&#x20;   flex:1;



\&#x20;   padding:10px;



\&#x20;   border:none;



\&#x20;   font-size:16px;



}







button{



\&#x20;   padding:10px 20px;



\&#x20;   border:none;



\&#x20;   background:#4CAF50;



\&#x20;   color:white;



\&#x20;   cursor:pointer;



}







button:hover{



\&#x20;   background:#45a049;



}



</head>



<body>



<div class="chat">

&#x20;   <div class="header">?? ChatBot</div>



&#x20;   <div class="messages" id="messages">

&#x20;       <div class="msg bot">

&#x20;           Bonjour ! Pose-moi une question.

&#x20;       </div>

&#x20;   </div>



&#x20;   <div class="input-area">

&#x20;       <input type="text" id="input" placeholder="Écris un message...">

&#x20;       <button onclick="send()">Envoyer</button>

&#x20;   </div>

</div>



<script>



function addMessage(text, type){



\&#x20;   const box=document.getElementById("messages");



\&#x20;   const div=document.createElement("div");



\&#x20;   div.className="msg "+type;



\&#x20;   div.textContent=text;



\&#x20;   box.appendChild(div);



\&#x20;   box.scrollTop=box.scrollHeight;



}







function botReply(message){



\&#x20;   message=message.toLowerCase();







\&#x20;   if(message.includes("bonjour") || message.includes("salut"))



\&#x20;       return "Bonjour ??";







\&#x20;   if(message.includes("ça va"))



\&#x20;       return "Oui, merci ! Et toi ?";







\&#x20;   if(message.includes("nom"))



\&#x20;       return "Je suis un petit chatbot en HTML.";







\&#x20;   if(message.includes("heure"))



\&#x20;       return "Il est " + new Date().toLocaleTimeString();







\&#x20;   if(message.includes("date"))



\&#x20;       return "Nous sommes le " + new Date().toLocaleDateString();







\&#x20;   if(message.includes("merci"))



\&#x20;       return "Avec plaisir ??";







\&#x20;   return "Je ne comprends pas encore cette question.";



}







function send(){



\&#x20;   const input=document.getElementById("input");



\&#x20;   const text=input.value.trim();







\&#x20;   if(text==="") return;







\&#x20;   addMessage(text,"user");







\&#x20;   setTimeout(()=>{



\&#x20;       addMessage(botReply(text),"bot");



\&#x20;   },500);







\&#x20;   input.value="";



}







document.getElementById("input").addEventListener("keypress",function(e){



\&#x20;   if(e.key==="Enter"){



\&#x20;       send();



\&#x20;   }



});





</body>

</html>

