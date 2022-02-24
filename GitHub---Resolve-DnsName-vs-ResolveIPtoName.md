<div>Sistem yöneticilerinin çok hozşuna gidecek olan bir ter bakış aslında normal şartlarda "Resolve-DnsName" komutu ile domain ait IP bilgisini veren varsayılan komutumuzun karşıtı olması için ReolveIPtoName çzöümünü sizlerle paylaşmak isterim.
        <br>
        </div>
        <div><br>
        </div>
        <div>Varsayılan "Resolve-DnsName" komutu ile domain yapısındaki ip, ns, mx gibi bilgileri öğrenebilirsiniz.
        <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Resolve-DnsName</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Windows PowerShell</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Copyright (C) Microsoft Corporation. All rights reserved.</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt; Resolve-DnsName shield.marvel.local</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Type&nbsp;&nbsp; TTL&nbsp;&nbsp; Section&nbsp;&nbsp;&nbsp; IPAddress</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ----&nbsp;&nbsp; ---&nbsp;&nbsp; -------&nbsp;&nbsp;&nbsp; ---------</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">shield.marvel.local&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; AAAA&nbsp;&nbsp; 1200&nbsp; Question&nbsp;&nbsp; fe80::568:93c8:f180:637d</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">shield.marvel.local&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1200&nbsp; Question&nbsp;&nbsp; 10.172.100.101</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt;</code></span></div>
        </div>
        <br>
        </div>
        <div>Detaylı olarak A, ns ve mx bilgisi için <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt; Resolve-DnsName emreozanmemis.com</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Type&nbsp;&nbsp; TTL&nbsp;&nbsp; Section&nbsp;&nbsp;&nbsp; IPAddress</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ----&nbsp;&nbsp; ---&nbsp;&nbsp; -------&nbsp;&nbsp;&nbsp; ---------</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">emreozanmemis.com&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3598&nbsp; Answer&nbsp;&nbsp;&nbsp;&nbsp; 178.1*.***.1**</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt; Resolve-DnsName emreozanmemis.com ns</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Type&nbsp;&nbsp; TTL&nbsp;&nbsp; Section&nbsp;&nbsp;&nbsp; NameHost</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ----&nbsp;&nbsp; ---&nbsp;&nbsp; -------&nbsp;&nbsp;&nbsp; --------</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">emreozanmemis.com&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; NS&nbsp;&nbsp;&nbsp;&nbsp; 3599&nbsp; Answer&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ns3.v*********.net</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">emreozanmemis.com&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; NS&nbsp;&nbsp;&nbsp;&nbsp; 3599&nbsp; Answer&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ns2.v*********.net</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">emreozanmemis.com&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; NS&nbsp;&nbsp;&nbsp;&nbsp; 3599&nbsp; Answer&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ns4.v*********.net</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt; Resolve-DnsName emreozanmemis.com mx</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">Name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Type&nbsp;&nbsp; TTL&nbsp;&nbsp; Section&nbsp;&nbsp;&nbsp; NameExchange&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Preference</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">----&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ----&nbsp;&nbsp; ---&nbsp;&nbsp; -------&nbsp;&nbsp;&nbsp; ------------&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ----------</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">emreozanmemis.com&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; MX&nbsp;&nbsp;&nbsp;&nbsp; 3599&nbsp; Answer&nbsp;&nbsp;&nbsp;&nbsp; emreozanmemis-com.mail.protection.outlook 0</code></span></div>
        <div style="background-color: #f8f8f8;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 195px !important;"><code style="color: #000000;">.com</code></span></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>benzer iş sürecini tersten düşünelim. elimizde IP var bu IP aderesine ait FQDN çözümlenmesine ihtiyacımız var. Bunun için çok basit bir script çalıştırdıktan sonra "ReolveIPtoName" komutu ile iş sürecinizi yönetebilirsiniz.
        <br>
        </div>
        <div><br>
        </div>
        <div>Çalıştırıalcak PowerShell script<br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">function ResolveIPtoName($IP) {</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">$ResolvingResults = ""</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">$ResolvingResults = @()</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">$IPList += @($IP)</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">foreach ($IP in $IPList) {</code></span></div>
        <div style="background-color: #f8f8f8;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 24px !important;"><code style="color: #000000;">try {$ResolvingResults += [System.Net.Dns]::GetHostEntry($IP)}</code></span></span></div>
        <div style="background-color: #ffffff;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 24px !important;"><code style="color: #000000;">catch{Write-Host $IP could not be Resolved -BackgroundColor Black -ForegroundColor Red}</code></span></span></div>
        <div style="background-color: #f8f8f8;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 24px !important;"><code style="color: #000000;">}
        </code></span></span></div>
        <div style="background-color: #ffffff;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 27px !important;">&nbsp;</span></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">$ResolvingResults | Select AddressList, HostName
        </code></span></div>
        <div style="background-color: #ffffff;"><span><code>&nbsp;&nbsp;&nbsp;&nbsp;</code><span style="margin-left: 12px !important;"><code style="color: #000000;">}</code></span></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div>Uygulama: <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt; function ResolveIPtoName($IP) {</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt; $ResolvingResults = ""</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt; $ResolvingResults = @()</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt; $IPList += @($IP)</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt; foreach ($IP in $IPList) {</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; try {$ResolvingResults += [System.Net.Dns]::GetHostEntry($IP)}</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; catch{Write-Host $IP could not be Resolved -BackgroundColor Black -ForegroundColor Red}</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt;</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt; $ResolvingResults | Select AddressList, HostName</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">&gt;&gt;&nbsp;&nbsp;&nbsp;&nbsp; }</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt;</code></span></div>
        </div>
        <br>
        </div>
        <div>Test: <br>
        </div>
        <div><br>
        </div>
        <div>
        <div class="reCodeBlock" style="border: 1px solid #7f9db9; overflow-y: auto;">
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">PS C:\Users\emreozanmemis.MARVEL&gt; ResolveIPtoName 10.172.100.101</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;">&nbsp;</span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">AddressList&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; HostName</code></span></div>
        <div style="background-color: #f8f8f8;"><span style="margin-left: 0px !important;"><code style="color: #000000;">-----------&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; --------</code></span></div>
        <div style="background-color: #ffffff;"><span style="margin-left: 0px !important;"><code style="color: #000000;">{fe80::568:93c8:f180:637d%4, 10.172.100.101} shield.marvel.local</code></span></div>
        </div>
        </div>
        <div><br>
        </div>
        <div><a href="https://social.technet.microsoft.com/wiki/cfs-file.ashx/__key/communityserver-wikis-components-files/00-00-00-00-05/56422.Capture.PNG"><img alt="" src="https://social.technet.microsoft.com/wiki/resized-image.ashx/__size/550x0/__key/communityserver-wikis-components-files/00-00-00-00-05/56422.Capture.PNG" style="border-width: 0px; border-style: solid;"></a></div>
        <div><br>
        </div>
        <div>Artık IP adresilerinin ait olduğu FQDNlerini rahatlıkla çözümlüyebilirsiniz.</div>