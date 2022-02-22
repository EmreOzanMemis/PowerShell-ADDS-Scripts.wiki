<div>Active Directory üzerinde login olan kullanıclar kadar hiç login olmayan kullancılarda önem arz etmektedir. Atıl kalan objlerin tesbiti için koly bir çözüm olarak görülebilir yada bu login olmayan kullanıcıların akibiyeti için önemli bir powershell scriptini
        sizlerle paylaşmak isterim. <br>
        </div>
        <div><br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Get-ADUser -LDAPFilter "(&amp;(&amp;(objectCategory=person)(objectClass=user)(!isCriticalSystemObject=TRUE))(|(lastLogon=0)(!(lastLogon=*))))"</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Komut Çıktısı:</div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis&gt; Get-ADUser -LDAPFilter "(&amp;(&amp;(objectCategory=person)(objectClass=user)(!isCriticalSystemObject=TRUE))(|(lastLogon=0)(!(lastLogon=*))))"</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">DistinguishedName : CN=testemre,CN=Users,DC=1web1medya,DC=com</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : True</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">GivenName&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : testemre</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : testemre</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : user</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectGUID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : 26e11b8f-ee01-4983-ace7-2879de3af9ea</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SamAccountName&nbsp;&nbsp;&nbsp; : emre</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : S-1-5-21-1346884540-3007984453-3019941278-1107</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Surname&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">UserPrincipalName : emre@1web1medya.com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">DistinguishedName : CN=test2,CN=Users,DC=1web1medya,DC=com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : True</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">GivenName&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : test2</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : test2</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : user</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectGUID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : a3853bd3-a800-40cf-b7aa-8537c78e62b4</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SamAccountName&nbsp;&nbsp;&nbsp; : test2</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : S-1-5-21-1346884540-3007984453-3019941278-1112</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Surname&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">UserPrincipalName : test2@1web1medya.com</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis&gt;</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Çıktı sonucunda hiç login olmamış kullanıcıları ve detaylarını görebilirsiniz.
        <br>
        </div>