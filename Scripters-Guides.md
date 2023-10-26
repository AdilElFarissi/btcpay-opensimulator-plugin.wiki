#### General Informations
<p>
In Opensimulator, a <a href="https://wiki.secondlife.com/wiki/Getting_started_with_LSL" target="_blank">Linden Scripting Language (LSL) script</a> is the the source code of a .DLL that when compiled (on save), acts and works like a plugin attached to the object where the script is, extending it's capabilities to allow all kind of interactions, animations and control.
</p>
<p>
Between the LSL features, there is the <a href="https://wiki.secondlife.com/wiki/Category:LSL_HTTP" target="_blank">HTTP I/O</a> that we use to interconnect an inWorld object with a BTCPay instance and the main role of the Opensimulator plugin is to secure a bit this interactions with a simple permissions layer that only allow the invoices creation to the authorized 3D Objects / Avatars without exposing sensive data like the Greenfield API keys and protect your BTCPay instance / store in same time. So, let's see how this works...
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
            <span style="color: #f00;">authorization("check")</span>;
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
For the new objects, the plugin returns the following Json that set the object's hover text to <span style="color: #f00;">"Out Of Service - Unknown Object"</span> and makes the object only useable by it's owner. Also, clicking the object opens a blue box ( <a href="https://wiki.secondlife.com/wiki/LlDialog" target="_blank" >llDialog</a> ) that invite the owner to register this object...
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
    <b>"success":</b> means that the object was successfully saved in the plugin database and appear in the "Pending Authorizations" box in the "Authorizations Manager" section. Now the object's hover text show <span style="color: #f00;">"Out Of Service - Missing Authorization"</span> and the click open a blue box ( <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a> ) that invite the owner to open her/his BTCPay store > plugin to authorize the object...
        </li>
        <li>
            <b>"fail":</b> mean something gose wrong in the registration part. The object' hover text will show <span style="color: #f00;">"Out Of Service - Fatal Error"</span> and the click open a blue box ( <a href="https://wiki.secondlife.com/wiki/LlLoadURL" target="_blank" >llLoadURL</a> ) that invite the owner to open her/his BTCPay store > plugin to investigate and fix...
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
Under construction - coming soon !