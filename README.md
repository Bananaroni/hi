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
    },1000);
    return false;
  ">What?</a>
</div>
