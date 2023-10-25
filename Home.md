<h3>Welcome to The BTCPay OpenSimulator Plugin wiki!</h3>
<p>
The OpenSimulator Plugin targets an audiance that already have a bit of experience not only with the technical part of Opensimulator but also with the HyperGrid economy and the ways to conduct an inWorld business... In majority standalones or grids operators, 3D hosting providers, contents creators and merchants, free or paid educative services and all kind of non-profit entities and organizations.
</p>
<p>
The Opensimulator plugin add to BTCPay a permissioned public interface similar to the Pay Button but adapted for the Opensimulator usages and allow:
<br>- Only 3D objects from a virtual world to interact with the plugin using LSL scripts.
<br>- Only the 3D objects that the store owner authorize in the "Authorizations Manager" section to create invoices in her/his store.
<br>- Only a maximum of 3 pending authorizations per store.
<br>You can see the interaction of the plugin and inWorld objects in <a href="https://www.youtube.com/watch?v=NTb8PPp0qco" target="_blank">this video</a>.
</p>
<img src="https://i.postimg.cc/5bBpPfhK/auth-page.jpg">

<p>
The scripts samples in the "LSL Scripts" section was made to interact with this plugin and handle the inWorld part like the objects registration and the invoices requests. Also handles the delivery of the purchased product / service after a successful payment (paid and confirmed) and the exceptions / failures.
</p>
<img src="https://i.postimg.cc/vQtsbRx0/lsl-page.jpg">
<p>
For the users:<br>
Each script in the "LSL Scripts" section is provided with a scripting helper that allow you to setup the script and the invoice parameters like the price or the parcel position and is already pre-setted using as default parameters your BTCPay server URL and IP, the store ID, the default currency and payment method that you have set in your store settings...
</p>
<p>
For the scripters:<br>
The scripts in the "LSL Scripts" section was made with 2 states and each handle a part of the process. So, you have just to read the <b><i>default</b></i> state to get the authorization part and the <b><i>authorized</b></i> state to get the invoicing part.
You can also merge both states in one and adapt them to your own cases of use. 
</p>
