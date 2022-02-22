<div>Active Directory yapınızdaki inactive kullancıların listesini görüntülemek ve işlem yapma süreçlerini hızlandırmak için işini kolaylaştıracak bir komutu sizlerle paylaşmak isterim. AD DS yapınızda inaktif durumda bulunan disable duruma getirilmiş kullancıları
        hiç giriş yapmayan kullanıcılar ile birlikte listeleyebilirsiniz. <br>
        </div>
        <div><br>
        </div>
        <div>Örneğin 30 gün geriye dönük olarak bir kontro lgerçekleştirelim disable ve hiç login olmamuş kullanıcları listeliyelim.
        <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Search-ADAccount -AccountInactive -UsersOnly -TimeSpan 30.00:00:00</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Komut çıktısı: <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis&gt; Search-ADAccount -AccountInactive -UsersOnly -TimeSpan 30.00:00:00</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">AccountExpirationDate :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">DistinguishedName&nbsp;&nbsp;&nbsp;&nbsp; : CN=Guest,CN=Users,DC=1web1medya,DC=com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LastLogonDate&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LockedOut&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Guest</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : user</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectGUID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : f5bf82ef-6046-40ba-9fa8-80a80924e178</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordExpired&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordNeverExpires&nbsp; : True</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SamAccountName&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : Guest</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : S-1-5-21-1346884540-3007984453-3019941278-501</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">UserPrincipalName&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">AccountExpirationDate :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">DistinguishedName&nbsp;&nbsp;&nbsp;&nbsp; : CN=krbtgt,CN=Users,DC=1web1medya,DC=com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LastLogonDate&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LockedOut&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : krbtgt</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : user</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectGUID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : fe388b38-b8c5-42df-8cba-1d9e3a218006</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordExpired&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : True</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordNeverExpires&nbsp; : False</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SamAccountName&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : krbtgt</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : S-1-5-21-1346884540-3007984453-3019941278-502</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">UserPrincipalName&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">AccountExpirationDate :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">DistinguishedName&nbsp;&nbsp;&nbsp;&nbsp; : CN=test,CN=Users,DC=1web1medya,DC=com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LastLogonDate&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : 9/3/2021 7:19:27 AM</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LockedOut&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : test</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : user</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectGUID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : 6a58a091-bf06-486b-8579-2ed0d9e289d2</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordExpired&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : True</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordNeverExpires&nbsp; : False</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SamAccountName&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : test</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : S-1-5-21-1346884540-3007984453-3019941278-1104</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">UserPrincipalName&nbsp;&nbsp;&nbsp;&nbsp; : test@1web1medya.com</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">AccountExpirationDate :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">DistinguishedName&nbsp;&nbsp;&nbsp;&nbsp; : CN=testemre,CN=Users,DC=1web1medya,DC=com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : True</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LastLogonDate&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LockedOut&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : testemre</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : user</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectGUID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : 26e11b8f-ee01-4983-ace7-2879de3af9ea</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordExpired&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordNeverExpires&nbsp; : True</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SamAccountName&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : emre</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : S-1-5-21-1346884540-3007984453-3019941278-1107</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">UserPrincipalName&nbsp;&nbsp;&nbsp;&nbsp; : emre@1web1medya.com</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">AccountExpirationDate :</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">DistinguishedName&nbsp;&nbsp;&nbsp;&nbsp; : CN=test2,CN=Users,DC=1web1medya,DC=com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : True</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LastLogonDate&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">LockedOut&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : test2</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectClass&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : user</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">ObjectGUID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : a3853bd3-a800-40cf-b7aa-8537c78e62b4</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordExpired&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : False</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PasswordNeverExpires&nbsp; : True</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SamAccountName&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : test2</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">SID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; : S-1-5-21-1346884540-3007984453-3019941278-1112</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">UserPrincipalName&nbsp;&nbsp;&nbsp;&nbsp; : test2@1web1medya.com</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Komut bizim için tüm inactive kullancıuları listeledi burda dikkat edilmesi gereken enabled statüsünün durumu ture ise kullanıcı aktif ancak hiç kullanılmamış false ise bu kullanıcı disable edilmiş anlamına gelmektedir. Ayrıca kullancıı üzerindeki password
        sürecininde bilgisini, SAM account bilgisinide görüntüleyebilirsiniz. <br>
        </div>