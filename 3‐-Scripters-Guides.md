#### General Informations
<p>
In Opensimulator, a <a href="https://wiki.secondlife.com/wiki/Getting_started_with_LSL" target="_blank">Linden Scripting Language (LSL) script</a> is the the source code of a .DLL that when compiled (on save), acts and works like a plugin attached to the object where the script is, extending it's capabilities to allow all kind of interactions, animations and control.
</p>
<p>
Between the LSL features, there is the <a href="https://wiki.secondlife.com/wiki/Category:LSL_HTTP" target="_blank">HTTP I/O</a> that we use to interconnect an inWorld object with a BTCPay instance and the main role of the Opensimulator plugin is to secure a bit this interactions with a simple permissions layer that only allow the invoices creation to the authorized 3D Objects / Avatars without exposing sensive data like the Greenfield API keys and protect your BTCPay instance / store in same time.
</p>
<p>
<i>Note: The scripts in the "LSL Scripts" section was made with 2 states and each handle a part of the process. So, you have just to read the <b>"default"</b> state to get the authorization part and the <b>"authorized"</b> state to get the invoicing part. You can also merge both states in one and adapt them to your own cases of use.</i><br><br>So, let's see how this works using the included scripts as example...
</p>
<p>
Because the Opensimulator plugin may have to handle 100s if not 1000s objects, is not a bad idea to divide the load by 2 public endpoints:
</p>
<span>One for the authorizations process (heavy load):</span>
<pre><code>BTCPayServerURL/opensim/authorization</code></pre>
<span>And the other for the invoicing part (limited load in the script level):</span>
<pre><code>BTCPayServerURL/opensim/invoices</code></pre>

#### The Authorization Process
<p>
The first thing that the script do on starting or when the object is clicked is asking the plugin about the object's status using the authorization() function with the "check" parameter.
</p>
<pre><code>/* Global variables needed in this code:
key avatar 
*/
    /* Request the object status when the script start...*/
    <a href="https://wiki.secondlife.com/wiki/State_entry" target="_blank" >state_entry</a>(){
        <b>authorization("check")</b>;     
    }
    /* Request the object status when the object is clicked by the object's owner...*/
    <a href="https://wiki.secondlife.com/wiki/Touch_start" target="_blank" >touch_start</a>(integer a){
        if(<a href="https://wiki.secondlife.com/wiki/LlDetectedKey" target="_blank" >llDetectedKey(0)</a> == <a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>){
            avatar = <a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>;
            <b>authorization("check")</b>;
        }
        else{
            <a href="https://wiki.secondlife.com/wiki/LlInstantMessage" target="_blank" >llInstantMessage</a>(<a href="https://wiki.secondlife.com/wiki/LlDetectedKey" target="_blank" >llDetectedKey(0)</a>,"You are not the owner of this item!");
        }
    }
</code></pre>
<p>
The plugin returns a Json that drive what the object will show, allow and do in the next steps. The plugin use the <a href="https://wiki.secondlife.com/wiki/LlHTTPRequest" target="_blank" >llHTTPRequest</a> headers to get/set the object's data and verify if is authorized or no. The authorization() function looks like this:
</p>

<pre><code>/* Global variables needed in this code:
string BTCPayServerURL
string storeID
key authorizationRequest_id
*/

authorization(string action){
    authorizationRequest_id = <a href="https://wiki.secondlife.com/wiki/LlHTTPRequest" target="_blank" >llHTTPRequest</a>(
        BTCPayServerURL +"/opensim/authorization",
        [
            HTTP_METHOD,"POST",
            HTTP_MIMETYPE,"application/x-www-form-urlencoded",
            HTTP_BODY_MAXLENGTH,16384,
            HTTP_VERIFY_CERT,FALSE, /* FALSE for 127.0.0.1 else TRUE */
            HTTP_CUSTOM_HEADER,"x-opensim-store-id",storeID,
            HTTP_CUSTOM_HEADER,"x-opensim-owner-home-url", <a href="http://opensimulator.org/wiki/OsGetAvatarHomeURI" target="_blank" >osGetAvatarHomeURI</a>(<a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner</a>()),
            HTTP_CUSTOM_HEADER,"x-opensim-object-host-url", <a href="http://opensimulator.org/wiki/OsGetGridHomeURI" target="_blank" >osGetGridHomeURI</a>()
        ],
        "action=" + action );
}<code></pre>
<p>
The result of the authorization() function is captured by <a href="https://wiki.secondlife.com/wiki/Http_response" target="_blank" >http_response</a> event handler.
</p>
<pre><code>/* Global variables needed in this code:
key avatar
key authorizationRequest_id
*/
    /* Capture the plugin response to authorization("check") and perform actions...*/
    <a href="https://wiki.secondlife.com/wiki/Http_response" target="_blank" >http_response</a>(key id, integer status, list metaData, string Response){
        if (status == 200 ){
            if (id == authorizationRequest_id){
                if(<a href="http://opensimulator.org/wiki/OsStringIndexOf" target="_blank" >osStringIndexOf</a>(Response,"ospError",0) == -1){ /* if not an "ospError" return */
                    string authStatus = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(Response,["status"]);
                    string authorized = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(Response,["authorized"]);
                    if(authStatus == "registred" && authorized == "True"){
                        /* Here our object is authorized and you can start the invoicing process.
                        In the included scripts, we switch to the authorized state that handles the invoicing. */
                        <a href="https://wiki.secondlife.com/wiki/State" target="_blank" >state</a> authorized;
                    }
                    else if(authStatus == "registred" && authorized == "False"){
                        /* Here the object is already registred but not authorized yet...*/
                        <a href="https://wiki.secondlife.com/wiki/LlSetText" target="_blank" >llSetText</a>("Out Of Service\nMissing Authorization",<1,0,0>,1.0);
                        if(avatar == <a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>){
                            <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a>(<a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>,"\nThis object is registred and waiting your authorization.\n\nPlease open this page and authorize this object. When done, click this object again to enable it...", BTCPayServerURL + "/stores/" + storeID + "/plugins/opensim");
                        }
                    }
                    else if(authStatus == "success" && authorized == "False"){
                        /* Here the object was successfully registred in the plugin side but not authorized yet...*/
                        <a href="https://wiki.secondlife.com/wiki/LlSetText" target="_blank" >llSetText</a>("Out Of Service\nMissing Authorization",<1,0,0>,1.0);
                        if(avatar == <a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>){
                            <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a>(<a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>,"\nThis object is registred and waiting your authorization.\n\nPlease open this page and authorize this object. When done, click this object again to enable it...", BTCPayServerURL + "/stores/" + storeID + "/plugins/opensim");
                        }
                    }
                    else if(authStatus == "unknown"){
                        /* Here the object is new and unknown to the plugin...*/
                        <a href="https://wiki.secondlife.com/wiki/LlSetText" target="_blank" >llSetText</a>("Out Of Service\nUnknown Object",<1,0,0>,1.0);
                        if(avatar == <a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>){
                            <a href="https://wiki.secondlife.com/wiki/LlDialog" target="_blank" >llDialog</a>(<a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>,"\nThis object is not linked to your BtcPay store yet!\n\nPlease, click [Register] to start the linking and authorization process...",["Register","Cancel"],channel);
                        }
                    }
                    else if(authStatus == "fail" && authorized == "False"){
                        /* Here the registration in the plugin side failed...*/
                        <a href="https://wiki.secondlife.com/wiki/LlSetText" target="_blank" >llSetText</a>("Out Of Service\nFatal Error",<1,0,0>,1.0);
                        if(avatar == <a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>){
                            <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a>(<a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>,"\nThis object failed to register!\n\nPlease open this page and investigate the problem and try again...", BTCPayServerURL + "/stores/" + storeID + "/plugins/opensim");
                        }
                    }
                }
                else{
                    /* Show the plugin errors if there is...*/
                    <a href="https://wiki.secondlife.com/wiki/LlSetText" target="_blank" >llSetText</a>("Out Of Service\nFatal Error",<1,0,0>,1.0);
                    <a href="https://wiki.secondlife.com/wiki/LlOwnerSay" target="_blank" >llOwnerSay</a>("\nError: \n" + <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(Response,["ospError"]));
                }
            }
        }
        else{
            /* Show errors in case of problems with your BTCPay server...*/
            <a href="https://wiki.secondlife.com/wiki/LlSetText" target="_blank" >llSetText</a>("Out Of Service\nFatal Error",<1,0,0>,1.0);
            <a href="https://wiki.secondlife.com/wiki/LlOwnerSay" target="_blank" >llOwnerSay</a>("\nError: \nDetected a problem with your BTCPay instance!\nStatus: " + status);
        }
    }
</code></pre>
<p>
For the new objects, the plugin returns the following Json that set the object's hover text to <i>"Out Of Service - Unknown Object"</i> and makes the object only useable by it's owner. Also, clicking the object opens a blue box ( <a href="https://wiki.secondlife.com/wiki/LlDialog" target="_blank" >llDialog</a> ) that invite the owner to register this object...
</p>
<pre><code>{"status":"unknown"}</code></pre>
<p>
When the object's owner click the [Register] button in the blue box ( <a href="https://wiki.secondlife.com/wiki/LlDialog" target="_blank" >llDialog</a> ), the script execute the authorization("register") function witn the "register" parameter under the <a href="https://wiki.secondlife.com/wiki/Listen" target="_blank" >listen</a> event handler:
</p>
<pre><code>/* Global variables needed in this code:
key avatar
*/
    <a href="https://wiki.secondlife.com/wiki/Listen" target="_blank" >listen</a>(integer channel, string name, key id, string Box){
        if(avatar == <a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a> && Box == "Register"){
           <b>authorization("register")</b>;
        }
    }
</code></pre>
<p>
and the plugin return one of the 2 possible status: 
</p>
<pre><code>{"status":"success","authorized":"False"}</code></pre>
Or
<pre><code>{"status":"fail","authorized":"False"}</code></pre>
<ul>
    <li>
    <b>"success":</b> means that the object was successfully saved in the plugin database and appear in the "Pending Authorizations" box in the "Authorizations Manager" section. Now the object's hover text show <i>"Out Of Service - Missing Authorization"</i> and the click open a blue box ( <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a> ) that invite the owner to open her/his BTCPay store > plugin to authorize the object...
        </li>
        <li>
            <b>"fail":</b> mean something gose wrong in the registration part. The object' hover text will show <i>"Out Of Service - Fatal Error"</i> and the click open a blue box ( <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a> ) that invite the owner to open her/his BTCPay store > plugin to investigate and fix...
        </li>
    </ul>
	<p>
    After a successful registration, the click on the object fire the authorization("check") but the returned Json will be:
	</p>
<pre><code>{"status":"registred","authorized":"False"}</code></pre>
    <p>
        Now, the object's owner have to login to her/his store > plugin, verify the object data and click the corresponding [Authorize] button. After that the object will appear in the "Authorized Objects" box and is allowed to request invoices from the owner's store.
        <br>This manual intervention proof that the user is a human and she/he is the owner of both: the used store and the inWorld object.
    <br><br>
    After a successful authorization, the script restart or the object click fires the authorization("check") and the return will be:
	</p>
<pre><code>{"status":"registred","authorized":"True"}</code></pre>
    That it for the authorization part... <br><br>
    <i>Note: For security reasons, the plugin do not allow more than 3 pending authorizations requests per store and the owner have to remove or authorize the pending objects to be able to add more objects registrations.</i>
   

#### The Invoicing Process
<p>For the invoicing part, the scripts do the majority of the job in term of verifications and the invoice request building and have a dedicated state (authorized) and a function. But before all, is important to know how the script protect itself and your store.
    </p>
    For each use, the script:
    <ul>
        <li>Allow only one avatar at time (current user) to request an invoice and interact with the object while processing.</li>
        <li>Allow only one invoice per avatar at time. If the current user click the object while processing, a blue box will appear inviting her/him to open the current invoice page.</li>
        <li>Request from Opensimulator a single time use and destructible endpoint URL using <a href="https://wiki.secondlife.com/wiki/LlRequestURL" target="_blank" >llRequestURL()</a> to capture the BTCPay notifications. 
        The life and the validity time of the generated endpoint depends on the invoice status and your store settings. The current endpoint is destroyed by <a href="https://wiki.secondlife.com/wiki/LlReleaseURL" target="_blank" >llReleaseURL()</a> in the reset() function when the invoice status is "expired" or "confirmed" or when the invoice was marked ("invalid" or "complete"). </li>
        <li>Generate a single time use random UUID and set it as "orderId" in the invoice parameters. The orderID play the role of a session ID and is destroyed by the reset() function.</li>
        <li>Check if the IP of the incoming notifications sender is the same as the "allowedHttpInIP" in the global variables.</li>
        <li>Check if the notification "url" start with the "BTCPayServerURL" that you have set in the global variables.</li>
        <li>Check if the notification "invoiceId" and the "orderId" are the same as the inMemory invoiceID and orderID.</li>
        <li>Reset the script / object and purge all the current invoice data at the end of the processing.</li>
        <li>Handles errors and make the object "Out Of Service" if needed.</li>
    </ul>
<p>
So, let's see this as LSL code by extending a bit the previous code... 
<br> In this example we will chain (on click) the authorization() and the invoice request using the plugin return in case of an authorized object to call the requestInvoice() function.
</p>
<pre><code>/* Global variables needed in this code:
key authorizationRequest_id
key IPNEndpointRequest_id
key avatar
string invoiceID
string invoiceURL
string orderID
string txStatus
integer active
*/
    <a href="https://wiki.secondlife.com/wiki/Touch_start" target="_blank" >touch_start</a>(integer n){
        if (avatar == NULL_KEY){
            avatar = <a href="https://wiki.secondlife.com/wiki/LlDetectedKey" target="_blank" >llDetectedKey(0)</a>;
            active = TRUE;
            <span style="color:#f00;">authorization("check")</span>;
        }
        else if (avatar != <a href="https://wiki.secondlife.com/wiki/LlDetectedKey" target="_blank" >llDetectedKey(0)</a>){
            <a href="https://wiki.secondlife.com/wiki/LlInstantMessage" target="_blank" >llInstantMessage</a>(<a href="https://wiki.secondlife.com/wiki/LlDetectedKey" target="_blank" >llDetectedKey(0)</a>, "This device is in use!/nPlease wait...");
        }
        else if (active && avatar == <a href="https://wiki.secondlife.com/wiki/LlDetectedKey" target="_blank" >llDetectedKey(0)</a> && txStatus != ""){
            <a href="https://wiki.secondlife.com/wiki/LlInstantMessage" target="_blank" >llInstantMessage</a>(avatar, "\nTransaction in progress!\nYour invoice ID is:\n"+ invoiceID +"\\nInvoice page at:\\n"+ invoiceURL +"\nPlease wait...");
            <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a>(avatar, "Click to open the payment page.\nYour invoice ID is : "+ invoiceID +"\\nThank you for your payment!", invoiceURL);
        }
    }
    <a href="https://wiki.secondlife.com/wiki/Http_response" target="_blank" >http_response</a>(key id, integer status, list metaData, string Response){
        if (status == 200 ){
            if (id == authorizationRequest_id){
                if(<a href="http://opensimulator.org/wiki/OsStringIndexOf" target="_blank" >osStringIndexOf</a>(Response,"ospError",0) == -1){ /* if not an Error */
                    string authStatus = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(Response,["status"]);
                    string authorized = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(Response,["authorized"]);
                    if(authStatus == "registred" && authorized == "True"){
                        /* We request our endpoint to capture the BTCPay notifications and is set later under http_request event */
                        IPNEndpointRequest_id = <a href="https://wiki.secondlife.com/wiki/LlRequestURL" target="_blank" >llRequestURL()</a>;
                        /* We cast a random key to string and set the invoice parameter "orderId". */
                        orderID = (string)<a href="https://wiki.secondlife.com/wiki/LlGenerateKey" target="_blank" >llGenerateKey()</a>;
                        /* If all the other invoice parameters are set, we fire the requestInvoice() function. */
                        requestInvoice();
                        txStatus = "new";
                    }
                }
            }
        }
    }
</code></pre>

<p>
The endpoint URL and the BTCPay notifications are captured by the <a href="https://wiki.secondlife.com/wiki/Http_request" target="_blank" >http_request</a> event handler. 
For example we get the endpoint URL requested by the <a href="https://wiki.secondlife.com/wiki/LlRequestURL" target="_blank" >llRequestURL()</a> and set the invoice parameter "serverIpn" like this:
</p>
<pre><code>/* Global variables needed in this code:
key IPNEndpointRequest_id
string IPNEndpointURL
*/
    <a href="https://wiki.secondlife.com/wiki/Http_request" target="_blank" >http_request</a>(key id, string method, string body){
        if (id == IPNEndpointRequest_id && method == URL_REQUEST_GRANTED){
            IPNEndpointURL = body;
            <a href="https://wiki.secondlife.com/wiki/LlHTTPResponse" target="_blank" >llHTTPResponse</a>(id, 200, ""); 
        }
    }
</code></pre>
<p>
The requestInvoice() function build and POST the invoice request to your BTCPay instance and must be called only after setting or populating the invoice parameters from the the script variables:
</p>
<pre><code>/* Global variables needed in this code:   
string BTCPayServerURL
string storeID
string currency
string price
string defaultPaymentMethod
string orderID
string IPNEndpointURL
string checkoutDesc
string notificationEmail
string redirectURL
string checkoutQueryString
key requestInvoice_id
*/
requestInvoice(){
    string formData = "";
    formData += "storeId="+  <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(storeID);
    formData += "&price="+  <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(price);
    formData += "&currency="+  <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(currency);
    formData += "&defaultPaymentMethod="+  <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(defaultPaymentMethod);
    formData += "&orderId="+  <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(orderID);
    formData += "&serverIpn="+  <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(IPNEndpointURL);   
    if (checkoutDesc != ""){
        formData += "&checkoutDesc="+ <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(checkoutDesc);
    }
    if (redirectURL != ""){
        formData += "&browserRedirect="+ <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(redirectURL);
    }
    if (notificationEmail != ""){
        formData += "&notifyEmail="+ <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(notificationEmail);
    }
    if (checkoutQueryString != ""){
        formData += "&checkoutQueryString="+ <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(checkoutQueryString);
    }
    string posData =  "{
                    'AppType':'AppNameOrReference',
                    'PayerName':'"+ <a href="http://opensimulator.org/wiki/OsKey2Name" target="_blank" >osKey2Name</a>(avatar) +"',
                    'PayerUUID':'"+ (string)avatar +"',
                    'ObjectName':'"+ <a href="https://wiki.secondlife.com/wiki/LlGetObjectName" target="_blank" >llGetObjectName()</a> +"',
                    'ObjectUUID':'"+ <a href="https://wiki.secondlife.com/wiki/LlGetKey" target="_blank" >llGetKey()</a> +"' 
                    }";
    formData += "&posData=" +  <a href="https://wiki.secondlife.com/wiki/LlEscapeURL" target="_blank" >llEscapeURL</a>(posData);
    requestInvoice_id = <a href="https://wiki.secondlife.com/wiki/LlHTTPRequest" target="_blank" >llHTTPRequest</a>(
        BTCPayServerURL +"/opensim/invoices",
        [
            HTTP_METHOD,"POST",
            HTTP_MIMETYPE,"application/x-www-form-urlencoded",
            HTTP_BODY_MAXLENGTH,16384,
            HTTP_VERIFY_CERT,FALSE, /* FALSE for 127.0.0.1 else TRUE */
            HTTP_CUSTOM_HEADER,"x-opensim-store-id",storeID,
            HTTP_CUSTOM_HEADER,"x-opensim-owner-home-url", <a href="http://opensimulator.org/wiki/OsGetAvatarHomeURI" target="_blank" >osGetAvatarHomeURI</a>(<a href="https://wiki.secondlife.com/wiki/LlGetOwner" target="_blank" >llGetOwner()</a>),
            HTTP_CUSTOM_HEADER,"x-opensim-object-host-url", <a href="http://opensimulator.org/wiki/OsGetGridHomeURI" target="_blank" >osGetGridHomeURI</a>()
        ],
        formData );
}</code></pre>
<p>
In the plugin side, for each incoming invoice request, the plugin verify the following points:
</p>
       <ul>
        <li>If the store ID is valid...</li>
        <li>If the price is not zero and the script's endpoint and the order ID are not empty...</li>
        <li>If the request headers contain some <a href="https://wiki.secondlife.com/wiki/LlHTTPRequest" target="_blank" >llHTTPRequest</a> specific headers needed for the authorization verification...</li>
        <li>If the the avatar and the object from their respective origins are authorized to create invoices in the store...</li>
        <li>If the posData is under 500 characters...</li>
       </ul>
<p>
If all is OK, the plugin use the form data to create the invoice and return the invoice ID and URL that are handled under <a href="https://wiki.secondlife.com/wiki/Http_response" target="_blank" >http_response</a>
     and open a blue box ( <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a> ) that invite the user to open the invoice page.
</p>
<pre><code>/* Global variables needed in this code:
key avatar
key requestInvoice_id
string invoiceID
string invoiceURL
*/
    <a href="https://wiki.secondlife.com/wiki/Http_response" target="_blank" >http_response</a>(key id, integer status, list metaData, string Response){
        if (status == 200 ){
            if (id == requestInvoice_id){
                invoiceID = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(Response, ["invoiceId"]);
                invoiceURL = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(Response, ["invoiceUrl"]);
                <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a>(avatar, "Click to open the payment page.\nYour invoice ID is : "+ invoiceID, invoiceURL);
            }
        }
        else {
            llOwnerSay("\nStatus :"+ status +"\nError : \n"+ Response);
            reset();
        }
    }
</code></pre>
<p>
At this point of the processing, the script is in wait of the user payment and the BTCPay notifications to perform some verifications and actions based on the notification data.
The notifications are captured by the <a href="https://wiki.secondlife.com/wiki/Http_request" target="_blank" >http_request</a> event handler:
</p>
<pre><code>/* Global variables needed in this code:
string BTCPayServerURL
string allowedHttpInIP
key avatar
string invoiceID
string orderID
*/
    <a href="https://wiki.secondlife.com/wiki/Http_request" target="_blank" >http_request</a>(key id, string method, string body){
        if (<a href="https://wiki.secondlife.com/wiki/LlGetHTTPHeader" target="_blank" >llGetHTTPHeader</a>(id, "x-remote-ip") == allowedHttpInIP && <a href="http://opensimulator.org/wiki/OsStringIndexOf" target="_blank" >osStringIndexOf</a>(<a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(body,["url"]), BTCPayServerURL,0) > -1){
            string invoiceOrderId = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(body, ["orderId"]);
            string invoiceId = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(body, ["id"]);
            string invoiceStatus = <a href="https://wiki.secondlife.com/wiki/LlJsonGetValue" target="_blank" >llJsonGetValue</a>(body, ["status"]);
            if (method == "POST" && invoiceOrderId == orderID && invoiceId == invoiceID){
                if(invoiceStatus == "expired" || invoiceStatus == "invalid"){
                    /* The invoice expired or marked invalid. We inform the owner and the user... */
                    <a href="https://wiki.secondlife.com/wiki/LlInstantMessage" target="_blank" >llInstantMessage</a>(avatar, "Operation Fail!\nInvoice ID: "+ invoiceID +" status is "+ invoiceStatus +".\nPlease try again or contact "+ llKey2Name(llGetOwner()) +" and provide your invoice ID: \n"+ invoiceID +"\nif you did a payment.");
                    if (notifications){
                        <a href="https://wiki.secondlife.com/wiki/LlOwnerSay" target="_blank" >llOwnerSay</a>("\nWarning: Invoice ID:\n"+ invoiceID +" Fail!\nStatus is "+ invoiceStatus);
                    }
                    /* We return status 200 to BTCPay... */
                    <a href="https://wiki.secondlife.com/wiki/LlHTTPResponse" target="_blank" >llHTTPResponse</a>(id, 200, "");
                    /* And the script reset the object and make it available for the next user. */
                    reset();
                }
                else if (invoiceStatus == "paid"){
                    /* The invoice was paid but not fully confirmed yet... We inform the user and the owner...*/
                    <a href="https://wiki.secondlife.com/wiki/LlInstantMessage" target="_blank" >llInstantMessage</a>(avatar, "\nThank you for your...\nInvoice ID: "+ invoiceID +" is paid and in wait of the usual confirmations.");
                    if (notifications){
                        <a href="https://wiki.secondlife.com/wiki/LlOwnerSay" target="_blank" >llOwnerSay</a>("\n"+ <a href="http://opensimulator.org/wiki/OsKey2Name" target="_blank" >osKey2Name</a>(avatar) +" donated "+ price +" "+ currency +"!\nYou have recived: "+ llJsonGetValue(body, ["btcPrice"]) +" "+ defaultPaymentMethod +".\nInvoice ID: "+ invoiceID +" Paid (waiting confirmations).");
                    }
                    /* We return status 200 to BTCPay... */
                    <a href="https://wiki.secondlife.com/wiki/LlHTTPResponse" target="_blank" >llHTTPResponse</a>(id, 200, "");
                }
                else if (invoiceStatus == "confirmed" || invoiceStatus == "complete"){
                    /* Now is the delivery time! The invoice was fully paid and confirmed. We inform the user and the owner and the object must do what is supposed to do after a successful payment. */
                    <a href="https://wiki.secondlife.com/wiki/LlInstantMessage" target="_blank" >llInstantMessage</a>(avatar, "\nThank you for your...(purchase, donation...)\nInvoice ID: "+ invoiceID +" was fully paid and confirmed.");
                    if (notifications == TRUE){
                        <a href="https://wiki.secondlife.com/wiki/LlOwnerSay" target="_blank" >llOwnerSay</a>("\nInvoice ID: " + invoiceID +" Confirmed.");
                    }
                    /* We return status 200 to BTCPay... */
                    <a href="https://wiki.secondlife.com/wiki/LlHTTPResponse" target="_blank" >llHTTPResponse</a>(id, 200, "");
                    /* The End :) The invoice was successfully handled and done. Now is time to reset the object and make it available for the next user. */
                    reset();
                }
            }
        }
        /* Just return status 200 to any */
        <a href="https://wiki.secondlife.com/wiki/LlHTTPResponse" target="_blank" >llHTTPResponse</a>(id, 200, "");
    }
</code></pre>
<p>And that it!</p>