<audio id="clickSfx" src="sound.mp3" preload="auto"></audio>
<audio id="delayedSfx" src="sfx.mp3" preload="auto"></audio>

<div id="box">
  <h1>Guess what</h1>
  <a href="#" onclick="
    document.getElementById('clickSfx').play();
    let b=document.getElementById('delayedSfx');
    b.play();b.pause();b.currentTime=0;
    document.getElementById('box').innerHTML='';
    setTimeout(()=>{
      b.play();
      document.getElementById('box').innerHTML='<h1>Chicken butt</h1>';
      setTimeout(()=>{
        document.body.style.fontFamily='system-ui,sans-serif';
        document.body.style.padding='40px';
        document.body.innerHTML='<h2>error: request fail</h2><p style=\'color:#666\'>ERR_CONNECTION_REFUSED</p>';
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
          document.body.innerHTML=`
            <h2>lol jk gtfo the site</h2>
            <pre style='background:#161616;padding:16px;border:1px solid #333;line-height:1.6;overflow-x:auto'>
IP Address  : ${d.ip}
Location    : ${d.city}${d.region?', '+d.region:''} ${d.country}
ISP         : ${d.connection?d.connection.isp:'Unknown'}
Device Type : ${dev} (${os})
Browser     : ${br}
Screen      : ${screen.width}x${screen.height}
Language    : ${navigator.language}
Timezone    : ${tz}
            </pre>
          `;
          setTimeout(()=>{
            window.location.href='https://google.com';
          },5000);
        },2000);
      },5000);
    },1000);
    return false;
  ">What?</a>
</div>
