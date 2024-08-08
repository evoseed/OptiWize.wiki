The algorithm that regulates the populating of the Public IP column is as follows:

* when the device is first onboarded on OptiWize, the system launches this command in the device `":put ([/tool fetch url="https://api.ipify.org/" http-method=get output=user as-value]->"data")"`; as you can see, this command fetches the data that the api. ipify.org site, which are precisely the IP from which you access the site;

* every night the system launches this command again and if necessary updates the column

* if you do not want to wait for the nightly update, you can click the "UPDATE" button to launch a manual update of the values
<img width="153" alt="UPDATE botton" src="https://github.com/user-attachments/assets/2e900110-e502-47ce-ba99-e38f62f32bb2">
