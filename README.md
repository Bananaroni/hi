<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body { margin: 0; padding: 20px; font-family: system-ui, -apple-system, sans-serif; box-sizing: border-box; }
  h1 { font-size: clamp(1.8rem, 7vw, 2.5rem); margin-top: 0; }
  a { font-size: clamp(1.1rem, 4.5vw, 1.3rem); }
  pre { white-space: pre-wrap; word-break: break-word; font-size: clamp(12px, 3.4vw, 14px); }
</style>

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
        document.body.style.fontFamily='system-ui,-apple-system,sans-serif';
        document.body.style.padding='24px';
        document.body.innerHTML='<h2 style=\'margin-top:0\'>error: request fail</h2><p style=\'color:#666\'>ERR_CONNECTION_REFUSED</p>';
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
            <h2 style='margin-top:0;font-size:clamp(1.2rem,5vw,1.5rem)'>lol jk gtfo the site</h2>
            <pre style='background:#161616;padding:14px;border:1px solid #333;border-radius:6px;line-height:1.6;white-space:pre-wrap;word-break:break-word;font-size:clamp(12px,3.4vw,14px)'>IP Address  : ${d.ip}
Location    : ${d.city}${d.region?', '+d.region:''} ${d.country}
ISP         : ${d.connection?d.connection.isp:'Unknown'}
Device Type : ${dev} (${os})
Browser     : ${br}
Screen      : ${screen.width}x${screen.height}
Language    : ${navigator.language}
Timezone    : ${tz}</pre>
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
