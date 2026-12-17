<div id="box" style="padding:12px;font-family:system-ui,-apple-system,sans-serif">
  <h1 style="font-size:clamp(2rem,8vw,2.6rem);margin:0 0 12px 0">Guess what</h1>
  <a href="#" style="font-size:clamp(1.2rem,5vw,1.4rem)" onclick="
    document.getElementById('clickSfx').play();
    let b=document.getElementById('delayedSfx');
    b.play();b.pause();b.currentTime=0;
    document.getElementById('box').innerHTML='';
    setTimeout(()=>{
      b.play();
      document.getElementById('box').innerHTML='<h1 style=\'font-size:clamp(2rem,8vw,2.6rem);margin:0\'>Chicken butt</h1>';
      setTimeout(()=>{
        document.body.style.margin='0';
        document.body.style.padding='24px';
        document.body.style.fontFamily='system-ui,-apple-system,sans-serif';
        document.body.innerHTML='<h2 style=\'font-size:clamp(1.4rem,6vw,1.8rem);margin:0 0 8px 0\'>error: request fail</h2><p style=\'color:#666;font-size:clamp(0.95rem,4vw,1.1rem);margin:0\'>ERR_CONNECTION_REFUSED</p>';
        setTimeout(async ()=>{
          let d={ip:'Hidden (AdBlock/VPN)',city:'Unknown',region:'',country:'',connection:{isp:'Unknown'}};
          try{let r=await fetch('https://ipwho.is');let j=await r.json();if(j.success)d=j;}catch(e){}
          let ua=navigator.userAgent;
          let dev=/Mobi|Android|iPhone|iPad/i.test(ua)?'Mobile / Tablet':'Desktop / Laptop';
          let os=/Windows/i.test(ua)?'Windows':/iPhone|iPad/i.test(ua)?'iOS':/Mac/i.test(ua)?'macOS':/Android/i.test(ua)?'Android':/Linux/i.test(ua)?'Linux':'Unknown OS';
          let br=/Edg/i.test(ua)?'Microsoft Edge':/Chrome/i.test(ua)?'Chrome':/Safari/i.test(ua)?'Safari':/Firefox/i.test(ua)?'Firefox':'Unknown Browser';
          let tz=Intl.DateTimeFormat().resolvedOptions().timeZone;
          document.body.style.background='#0d0d0d';
          document.body.style.color='#00ff66';
          document.body.style.fontFamily='monospace';
          document.body.style.padding='20px';
          document.body.innerHTML=`
            <h2 style='margin:0 0 14px 0;font-size:clamp(1.3rem,5.5vw,1.6rem)'>lol jk gtfo the site</h2>
            <pre style='background:#161616;padding:14px;border:1px solid #333;border-radius:6px;line-height:1.6;white-space:pre-wrap;word-break:break-word;font-size:clamp(12px,3.6vw,14px);margin:0'>IP Address  : ${d.ip}
Location    : ${d.city}${d.region?', '+d.region:''} ${d.country}
ISP         : ${d.connection?d.connection.isp:'Unknown'}
Device Type : ${dev} (${os})
Browser     : ${br}
Screen      : ${screen.width}x${screen.height}
Language    : ${navigator.language}
Timezone    : ${tz}</pre>
          `;
          setTimeout(()=>{
            window.location.href='https://bananaroni.github.io/hi/tip/index.html';
          },5000);
        },2000);
      },5000);
    },1000);
    return false;
  ">What?</a>
</div>
<audio id="clickSfx" src="sound.mp3" preload="auto"></audio>
<audio id="delayedSfx" src="sfx.mp3" preload="auto"></audio>
<img src="data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7" style="display:none" onload="let m=document.querySelector('meta[name=viewport]')||document.createElement('meta');m.name='viewport';m.content='width=device-width,initial-scale=1';document.head.appendChild(m)">
