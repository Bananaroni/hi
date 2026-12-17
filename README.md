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
        setTimeout(()=>{
          document.body.innerHTML='<h2>lol jk gtfo the site</h2>';
          setTimeout(()=>{
            window.location.href='https://google.com';
          },2000);
        },2000);
      },5000);
    },1000);
    return false;
  ">What?</a>
</div>
