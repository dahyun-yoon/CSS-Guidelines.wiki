
<p>&nbsp;</p>
<p><a href="http://www.hancom.com">www.hancom.com</a>&nbsp;의 호환성은 IE10으로 설정되어 있다.&nbsp;</p>
<p><span style="color: rgb(255,0,0);"><span class="html-tag">&lt;meta <span class="html-attribute-name">http-equiv</span>=&quot;<span class="html-attribute-value">X-UA-Compatible</span>&quot; <span class="html-attribute-name">content</span>=&quot;<span class="html-attribute-value">IE=10</span>&quot; /&gt;</span>&nbsp;</span></p>
<p><ac:image><ri:attachment ri:filename="image2018-9-4 10:21:25.png" /></ac:image></p>
<p><span style="color: rgb(0,0,0);">호환성 리스트에 대해 추가 혹은 삭제를 원할 시 Microsoft 담당자에게 요청 할 수 있다. &quot;<span style="color: rgb(0,0,255);"><a href="mailto:iepo@microsoft.com"><span style="color: rgb(0,0,255);">iepo@microsoft.com</span></a></span>&quot;</span></p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="2c673c7d-892a-4089-bca6-58095b844d25"><ac:parameter ac:name="title">www.hancom.com 호환성 리스트 적용</ac:parameter><ac:rich-text-body>
<p><span style="color: rgb(0,0,0);"><a href="http://www.hancom.com/">www.hancom.com</a>의 호환성 리스트 적용(2018.09.04)</span></p>
<ul>
<li><span class="html-tag"><a href="https://iecvlist.microsoft.com/IE11/1387494476607/iecompatviewlist.xml">The IE11 Compatibility View List</a></span><br /><a href="https://iecvlist.microsoft.com/IE11/1387494476607/iecompatviewlist.xml">https://iecvlist.microsoft.com/IE11/1387494476607/iecompatviewlist.xml</a><br />&lt;domain<span class="html-attribute">&nbsp;<span class="html-attribute-name">docMode</span>=&quot;<span class="html-attribute-value">EmulateIE10</span>&quot;</span><span class="html-attribute">&nbsp;<span class="html-attribute-name">versionVector</span>=&quot;<span class="html-attribute-value">10</span>&quot;</span><span class="html-attribute">&nbsp;<span class="html-attribute-name">uaString</span>=&quot;<span class="html-attribute-value">IE10 Trident 6.0 Token</span>&quot;</span><span class="html-attribute">&nbsp;<span class="html-attribute-name">trackingid</span>=&quot;<span class="html-attribute-value">481134</span>&quot;</span>&gt;<span class="text" style="color: rgb(0,0,0);"><a href="http://hancom.com/">hancom.com</a></span><span class="html-tag">&lt;/domain&gt;</span></li></ul>
<p>&nbsp;</p>
<ul>
<li><span style="color: rgb(0,0,0);">The IE11 on Windows 10 Compatibility View List</span><br /><span style="color: rgb(0,0,0);"><span class="html-tag"><a href="http://cvlist.ie.microsoft.com/IE11/1426178821/iecompatviewlist.xml">http://cvlist.ie.microsoft.com/IE11/1426178821/iecompatviewlist.xml</a></span></span><br /><span style="color: rgb(0,0,0);"><span class="html-tag">&lt;domain<span class="html-attribute">&nbsp;<span class="html-attribute-name">docMode</span>=&quot;<span class="html-attribute-value">EmulateIE10</span>&quot;</span><span class="html-attribute">&nbsp;<span class="html-attribute-name">uaString</span>=&quot;<span class="html-attribute-value">IE 10</span>&quot;</span><span class="html-attribute">&nbsp;<span class="html-attribute-name">trackingid</span>=&quot;<span class="html-attribute-value">481134</span>&quot;</span>&gt;</span><span class="text"><a href="http://hancom.com/">hancom.com</a></span><span class="html-tag">&lt;/domain&gt;</span></span></li></ul></ac:rich-text-body></ac:structured-macro>
<p>&nbsp;</p>
<p>기타 호환성 리스트 관련 정보</p>
<hr />
<h1>Understanding the Compatibility view list</h1>
<p>Websites that are designed for older versions of Windows Internet Explorer don't always display as expected in the current version. We addressed this in Windows Internet Explorer 8 by adding the Compatibility View function that allows users to &quot;revert&quot; to a previous browser version.</p>
<p>Examples of incompatibility issues that are addressed by Compatibility View include incorrect browser or feature detection. Today many sites use browser detection instead of feature and behavior detection to give Internet Explorer (IE) markup that is not interoperable with modern web standards. This can result in major functionality breaks on sites when rendered in newer versions of IE.</p>
<p>Compatibility View allows content designed for older web browsers to render well in newer versions of Internet Explorer. The Compatibility View (CV) List automatically displays the content of websites in Compatibility View without further interaction.</p>
<h2 class="heading-with-anchor">Why is a site added to the CV List?<a class="docon docon-link heading-anchor" style="text-align: center;" href="https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/compatibility/gg622935(v=vs.85)#why-is-a-site-added-to-the-cv-list"></a></h2>
<p>We only add a site to the Compatibility View List when the site:</p>
<ul style="margin-left: 38.0px;">
<li>Is designed to run in an older version of Internet Explorer</li>
<li>Doesn't run well in Edge mode.</li>
<li>Doesn't declare an &quot;X-UA-Compatible-&quot; meta tag or header</li></ul>
<h2 class="heading-with-anchor">Updating the CV List<a class="docon docon-link heading-anchor" style="text-align: center;" href="https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/compatibility/gg622935(v=vs.85)#updating-the-cv-list"></a></h2>
<p>The CV List is an XML file on &quot;<a href="http://Microsoft.com">Microsoft.com</a>&quot;. We can update the list monthly, which means we can accommodate site developer requests to remove updated sites. Users automatically get updates.</p>
<p>In order to continue to reduce the size of the CV List,&nbsp;<span>we encourage site developers to update their sites and serve the same markup they use with other browsers</span>. At a minimum, sites should take advantage of the &quot;X-UA-Compatible-&quot; meta tag to specify a legacy document mode until the site is updated.</p>
<h3 class="heading-with-anchor">Steps to remove your site from the IE CV List<a class="docon docon-link heading-anchor" style="text-align: center;" href="https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/compatibility/gg622935(v=vs.85)#steps-to-remove-your-site-from-the-ie-cv-list"></a></h3>
<ul style="margin-left: 38.0px;">
<li>Verify that your site works well in in the latest web standards or Edge mode. Start by turning off compatibility mode in IE before navigating to your website so that compatibility issues will appear. Do this by clearing the&nbsp;<span>Use Microsoft Compatibility Lists</span>check box in the Compatibility View Settings dialog box (ALT key to show menus -&gt; select&nbsp;<span>Tools</span>&nbsp;-&gt; select&nbsp;<span>Compatibility View settings</span>).</li></ul>
<p style="margin-left: 90.0px;"><ac:image><ri:url ri:value="https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/compatibility/images/gg622935.compatibilityviewsettingsdialog%28en-us%2cvs.85%29.png" /></ac:image></p>
<ul style="margin-left: 38.0px;">
<li>Look for any compatibility issue on your website. You can also use the F12 developer tools to resolve any compatibility issues.</li>
<li>Please note, the ability to add sites to a user&rsquo;s local CV list has been removed from Microsoft Edge. You can stop using the CV list entirely by going to about:flags in the address bar and unchecking Use Microsoft compatibility lists</li>
<li>The next step is to see if your website is on the CV list. Check the Internet Explorer CV List(s) to see if your site is on one of these lists:
<ul style="margin-left: 20.0px;">
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=620451">The Edge Compatibility View List</a></li>
<li><span style="color: rgb(255,0,0);"><a href="http://go.microsoft.com/fwlink/p/?linkid=620452"><span style="color: rgb(255,0,0);">The IE11 on Windows 10 Compatibility View List</span></a></span></li>
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=620453">The Edge on Phone Compatibility View List</a></li>
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=518124">The IE9 Compatibility View List</a></li>
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=518125">The IE10 Compatibility View List</a></li>
<li><span style="color: rgb(255,0,0);"><a href="http://go.microsoft.com/fwlink/p/?linkid=518126"><span style="color: rgb(255,0,0);">The IE11 Compatibility View List</span></a></span></li>
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=518127">The IE10 on Windows Phone 8.0 Compatibility View List</a></li>
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=518128">The IE11 on Windows Phone 8.1 Compatibility View List</a></li>
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=518129">The IE11 on Windows Phone 8.1 GDR1 Compatibility View List</a></li>
<li><a href="http://go.microsoft.com/fwlink/p/?linkid=518130">The XboxOne Compatibility View List</a></li></ul></li></ul>
<p>These are the lists Internet Explorer uses to determine whether to render the website in compatibility mode.</p>
<h3 class="heading-with-anchor">Microsoft Edge<a class="docon docon-link heading-anchor" style="text-align: center;" href="https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/compatibility/gg622935(v=vs.85)#microsoft-edge"></a></h3>
<p>Microsoft Edge has removed legacy Internet Explorer technologies like ActiveX controls, Toolbars, BHOs, Vbscript, etc. If your site relies on these controls, you should:</p>
<ol style="margin-left: 38.0px;">
<li>Investigate moving away from these controls as much as possible. For video, please see the Microsoft Edge Blog &ldquo;<a href="http://go.microsoft.com/fwlink/p/?linkid=620508">Moving to HTML5 Premium Media</a>&rdquo;</li>
<li>Communicate to your users how they can continue to use your website. For instance, Our site is currently testing the new Microsoft Edge browser. Until our tests are complete, it may not function correctly. Please continue to use Internet Explorer until we are done with our testing and provide a notice of compatibility</li>
<li>Lastly, email&nbsp;<a href="mailto:iepo@microsoft.com">iepo@microsoft.com</a>&nbsp;with the following information and ask that your site be removed from either the IE or Microsoft Edge CV List when your updates are live on the web:
<ul style="margin-left: 38.0px;">
<li>Owner Name</li>
<li>Corporate Title</li>
<li>Email Address</li>
<li>Telephone Number</li>
<li>Company Name</li>
<li>Street Address</li>
<li>Website Address</li>
<li>Target platform (Desktop, Phone, Xbox)</li>
<li>CV List(s) from which the website is to be removed. Microsoft will review the provided information and remove your site from the Compatibility View List at the next scheduled list update.</li></ul></li></ol>
<p>참조:&nbsp;<a href="https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/compatibility/gg622935(v=vs.85)">https://docs.microsoft.com/en-us/previous-versions/windows/internet-explorer/ie-developer/compatibility/gg622935(v=vs.85)</a></p>
