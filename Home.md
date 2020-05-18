<style>
/* CSS Document */
/* simple flip cards */

body {
  /*  background-color: #100e17;*/
  background-color: #EBE9F0;
  font-family: 'Open Sans', sans-serif;
  font-size:14.333px;
  letter-spacing:normal;
}
p {
  padding-top: 4px;
}


.flip-card-back h3 {
  padding-top: 5px;
  padding-bottom:0px;
  color: #ffffff;
}

.flip-card-front h3 {
  border-bottom: thin dotted #fcfcfc; 
  color:#ffffff;
  margin-bottom:14px;
}

.flip-card-front h5 {
  color: #ffffff;
  font-size:.75em;
  font-weight:300;
  border-radius: 25px;
  border:thin solid #fcfcfc;
  font-style:oblique;
  text-align: center;
  padding:3px;
}
  
/* apply this to all img selector with class side */
img.side {
  border-radius: 5px;
  border: thin solid #151615;
  width: 10vw;
  float: left;
  margin: 5px 5px 5px 0;
}
.well a {
  color: #030C2C!important;
  text-decoration: none;
  border-bottom: thin dotted #582820;
}

  /* all 'a' elements within flip-card-back class */
.flip-card-back a {
  text-decoration: none;
  color: #ffffff!important;
  border-bottom: thin dotted #ffffff;
  cursor: pointer;
}
  
.fancy {
  display: inline-flex!important;
  margin-bottom: 50px;
  height:175px;
  width:27%;
  margin-left: 50px;
  left: calc(75% - 300px);
  background-color: transparent;
  color: #ffffff!important;
  border-bottom: thin dotted #ffffff;
}
  
.fancy2 {
    background: -webkit-linear-gradient(top left, #02eeff 0%,  #026da2 100%);
     background: -o-linear-gradient(top left, #02eeff 0%, #026da2 100%);
     background: linear-gradient(to bottom right, #02eeff 0%,  #026da2 100%);
    width:100%;
    height:100%;
    padding:3px;
    border-radius:10px;
  }

.flip-card {
  background-color: transparent;
  width: 175px;
  height: 200px;
  perspective: 1000px;
}

.flip-card-inner {
  position: relative;
  width: 100%;  /*  allow flipping at the center */
  height: 100%;
  text-align: center;
  transition: transform 0.6s ease;
  transform-style: preserve-3d;
  box-shadow: 0 4px 8px 0 rgba(0,5,0,0.25);
  border-radius: 30px;
}


.flip-card-front, .flip-card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  
  text-align: left;
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
  box-shadow: 0 4px 8px 0 rgba(0,5,0,0.45);
  border-radius: 30px;
  padding: 15px;
}
.flip-card-front {
  background-image: linear-gradient(to bottom right, rgba(0,204,153,.8), rgba(0,200,200,.5));
  color: #ffffff;
  font-size: 1.1em;
  padding: 20px;
}
  
.flip-card-back {
  background-color: #2980b9;
  color: white;
  transform: rotateY(180deg);
  font-size:.85em;
  height:225px;
  width:275px;
  padding:10px;
}

.flip-card:hover .flip-card-inner {
  transform: rotateY(.5turn) translateX(-43px);
  transform-origin: center;
  transition: transform .6s ease-in-out; 
}


.text-shadow {
text-shadow: 1px 1px rgba(0, 0, 0, 0.04), 2px 2px rgba(0, 0, 0, 0.04), 3px 3px rgba(0, 0, 0, 0.04), 4px 4px rgba(0, 0, 0, 0.04), 0.125rem 0.125rem rgba(0, 0, 0, 0.04), 6px 6px rgba(0, 0, 0, 0.04), 7px 7px rgba(0, 0, 0, 0.04), 8px 8px rgba(0, 0, 0, 0.04), 9px 9px rgba(0, 0, 0, 0.04), 0.3125rem 0.3125rem rgba(0, 0, 0, 0.04), 11px 11px rgba(0, 0, 0, 0.04), 12px 12px rgba(0, 0, 0, 0.04), 13px 13px rgba(0, 0, 0, 0.04), 14px 14px rgba(0, 0, 0, 0.04), 0.625rem 0.625rem rgba(0, 0, 0, 0.04), 16px 16px rgba(0, 0, 0, 0.04), 17px 17px rgba(0, 0, 0, 0.04), 18px 18px rgba(0, 0, 0, 0.04), 19px 19px rgba(0, 0, 0, 0.04), 1.25rem 1.25rem rgba(0, 0, 0, 0.04);
}
</style>


<div id="content" class="container"   role="main" tabindex="0"  > 

<div class="well"
    		style="width:100%!important;box-shadow: 0 4px 8px 0 rgba(0,5,0,0.35);padding-bottom:5px">
  <p style="margin-bottom:6px;padding-top:0px"/>
  
  
 <div style="float:left;">
    <iframe src="https://cyberbotics.com/assets/movies/robots.webm?autoplay=1"  allow="autoplay" class="postcard-image"   title="Webots Intro Video" style="border:1 solid #c8ffc8;border-radius:10px;margin-right:10px;margin-top:15px;width:300px;" >
    </iframe>
   <div style="z-index:99;position:relative;top:-150px; "><a href="https://cyberbotics.com/" target="_blank">
     <h4 style="padding-left:60px;color:#ffffff"> Video from Webots </h4></a></div>
    </div>
  
  Three robotics and CS enthusiasts, Ethan Wu, Jeffrey Cheng, and Victor Hu delved their time into more advanced projects without the physical robot using the Open-Source platform called Webots. 
  <p style="margin-bottom:10px"/>
  Webots has been designed for a professional use and is widely used in industry, education and research. <a href="https://cyberbotics.com/">Cyberbotics </a> maintains Webots as its main product continuously since 1998. <a href="https://cyberbotics.com/doc/guide/tutorial">Here is a link </a>to their official tutorial website. 
  <p style="margin-bottom:10px"/>
     
   <div style="float:right;margin-left:20px;">
      <img src="./sr/img/robot/erebus-field.jpg" style="width:200px;border-radius:10px;border:1px solid #1c1c1c" alt="Erebus / Webots  Field"/>
      <div style="z-index:99;position:relative;top:-20px;">
       <h5 style="padding-left:40px;color:#AB9C02;-webkit-text-stroke: thin #7E7301;"> Erebus/Webots World.</h5></div>
    </div>
  
     Jeffrey and Victor will hold several online <b>Q&A</b> Webinars between May and June. This series of webinars will focus on using the simulation environment called <a href="https://github.com/Shadow149/Erebus/wiki" target="_blank">&quot;Erebus&quot; </a>, a rescue simulation Webots-based competition environment designed for semi-experienced to highly experienced programmers. 
    <p/><p/>
     <font class="alert"> Please do review the video prior to the corresponding scheduled session. </font><b>Come prepared with questions</b> will maximize productivity of the meetings. 
  
    <p/><p/>
  
    Come to join them at the webinars potentially even participate in Robotics Simulation Competitions in either regional or even world level.
    <p style="margin-bottom:10px"/>
    The following shows the schedule of upcoming webinar sessions. 
   <div class="row">
    <div class=" cols-sm-6 col-md-6">
			<!--... add to calendar -->
			<button class="small"  style="margin-left:0;margin-right">
				<a target="_blank" href="https://calendar.google.com/event?action=TEMPLATE&amp;tmeid=NGd2N2lsMHI2aWVkMWw1c3F1OGNuMm83OGwgc3Rvcm1pbmdyb2JvdHMyQG0&amp;tmsrc=stormingrobots2%40gmail.com">
          <img border="0" style="height:18px;margin:0px;padding:0px"  alt="google calendar" src="https://www.google.com/calendar/images/ext/gc_button1_en.gif"/> <i class="fa fa-calendar-day"> </i> Add to Google Calender</a>	
			</button>
		
			<button class="small" style="margin-left:0;margin-right:0;">
				<a href="https://www.stormingrobots.com/prod/pdf/Robot Simulation - Webots Webinars.ics"><i class="fa fa-calendar-day"> </i> Add to Outlook calendar</a>
			</button>
		</div>
  </div>
 
</div>
  
<div class="row" >
  <div id="main-content" class="col-md-9" role="main" style="padding-left:5px;border-right:thin solid #171420">
     
     <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front">
          <div class="fancy2 text-shadow">
          <h3>Resources&nbsp;<i class="fas fa-ellipsis-h"></i> </h3> 
            <h5>
              Webinar Hosts<br/>Advisors<br/>
                Resource Links<br/>Contact.</h5> 
           
          </div>
        </div>
        <div class="flip-card-back">
          <h3 style="display:inline">&nbsps;&nbsp;Webinars Hosts:</h3>&nbsp;&nbsp;&nbsp;<a href="#Jeffrey">Jeffrey Cheng</a> and <a href="#Victor">Victor Hu</a>. <p/>    
          <h3 style="display:inline">Advisors: </h3>&nbsp;&nbsp;&nbsp; 
          <a href="https://www.csail.mit.edu/person/josephine-hughes" target="_blank" >Dr. Josephine Hughes</a> and <a href="https://www.stormingrobots.com/prod/ourstaff.html"  target="_blank">Elizabeth Mabrey</a>.<p/>
          <h3>Resources Links</h3>
           <ul style="padding-left:20px">
             <li style="margin-bottom:4px"><a href="https://github.com/Shadow149/Erebus/wiki" target="_blank">Erebus Webots Tutorial Site.</a></li>
            <li style="margin-bottom:4px"><a href="https://junior.robocup.org/" target="_blank">Link to RobocupJunior Site.</a></li>
            <li style="margin-bottom:4px" ><a href="https://cyberbotics.com/" target="_blank">Cyberbotics - Webots Official Site.</a></li>
            
             <li style="margin-bottom:4px">For questions: <a href="https://junior.forum.robocup.org/c/robocupjunior-rescue/with-new-simulation-platforms">RoboCupJunior Forum</a></li>
               
             <li style="display:none"><a onclick="ml('office', 'stormingrobots', 'Questions about Webots Webinars', '    ')" style="cursor:pointer"><i class="fas fa-comment-dots">&nbsp;</i>Email Us</a> questions about these webinars.</li>
          
            </ul>
        </div>
      </div>
    </div>
    
    <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front">
          <h3>May 23rd&nbsp;<i class="fas fa-ellipsis-h"></i></h3>
          How to get started with Webots.
          <p/>
          <h5><i class="fas fa-ellipsis-h"></i>&nbsp; Video and Details.</h5> </div>
        <div class="flip-card-back">
          <h3>What  ( Watch <a href="https://youtu.be/fst9adyfAEY"> <i class="fa fa-video">&nbsp;</i>this Video</a> before meeting)</h3>
          Complete installation and get started running a sample.
          <p> Learn to manipulate the fundamentals such as camera, scene tree and Erebus/Webots UI. </p>
          <h3>When:  May 23rd. 1 to 1:45pm (EST)</h3>
          <h3 style="display:inline">Where: </h3>&nbsp;&nbsp;
              <a href="https://stormingrobots.zoom.us/j/97880054398">Zoom  Q&A meeting. </a> 
        </div>
      </div>
    </div>
    <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front"> <h3>May 27th</h3>
          Learn basic motion navigation. </div>
        <div class="flip-card-back">
          <h3>What</h3>
          Learn how to perform basic motions navigation including encoder manipulation, as well as using an abstracted user-friendly  basic gyro function for more accurate orientation.
          <p/>
          <h3>When:  May 27th. 1:00pm (EST)<span style="font-size:.75em"> - Subject to change</span></h3>
          <h3 style="display:inline">Where: </h3>&nbsp;&nbsp;
          Zoom Q&A meeting. Link will be posted no later than 5/26. 
        </div>
      </div>
    </div>
    <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front"><h3> May 30th</h3>

          Know about basic sensor capabilities of the virtual  robot. </div>
        <div class="flip-card-back">
          <h3>What:</h3>
          <p>Learn to program with the individual sensors including ultrasonic , gps, and cam on the virtual robot, including pros and cons.</p>
          <h3>When:  May 30th - 1:00pm (EST)&nbsp;&nbsp;<span style="font-size:.75em"> - Subject to change</span></h3>
          <h3 style="display:inline">Where: </h3>&nbsp;&nbsp;
          Zoom Q&A meeting. Link will be posted no later than 5/29. 
        </div>
      </div>
    </div>
    <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front"><h3>June 6th:</h3>
  
          How to perform victim retrieval. </div>
        <div class="flip-card-back">
          <h3>What: </h3>
          <p>Learn the fundamentals required to detect objects include target items as well as the game mechanics of the delivery process.</p>
          <h3>When:  June 6th - 1:00pm (EST)&nbsp;&nbsp;<span style="font-size:.75em"> - Subject to change</span></h3>
          <p/>
          <h3 style="display:inline">Where: </h3>&nbsp;&nbsp;
          Zoom Q&A meeting. Link will be posted no later than 6/5. 
        </div>
      </div>
    </div>
    <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front"><h3> June 13th</h3>
          Learn preliminary steps for a better navigation algorithm. </div>
        <div class="flip-card-back">
          <h3>What: </h3>
          <p>  Gain experience to navigate the internal area of the fields even where there is no wall, because of the limitation of the distance sensors.. OutCome: understanding  mapping  data structure .
          </p>
          <h3>When:  June 13th - 1:00pm (EST)&nbsp;&nbsp;<span style="font-size:.75em"> - Subject to change</span></h3>
          <h3 style="display:inline">Where: </h3>&nbsp;&nbsp;
          Zoom Q&A meeting. Link will be posted no later than 6/12. 
        </div>
      </div>
    </div>
    <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front"><h3>June 20th:</h3>
    
          Get started with Shortest Path - Breadth First Search. </div>
        <div class="flip-card-back">
          <h3>What: </h3>
          <p>Gain more in-depth understanding in the navigation algorithm to perform shortest path search and how that is integrated with the existing virtual robot. </p>
          <h3>When:  June 20th - 1:00pm (EST)&nbsp;&nbsp;<span style="font-size:.75em"> - Subject to change</span></h3><p/>
          <h3 style="display:inline">Where: </h3>&nbsp;&nbsp;
          Zoom Q&A meeting. Link will be posted no later than 6/19.
        </div>
      </div>
    </div>
    <div class="flip-card fancy">
      <div class="flip-card-inner">
        <div class="flip-card-front"><h3>June 27th:</h3>
           Improve navigation with algorithms such as Dijkstra, and A*. </div>
        <div class="flip-card-back">
          <h3>What:</h3>
          <p>***Subject to be modified depending upon feedback regarding the previous webinars.</p>
          <h3>When:</h3>
          TDB
          <p/>
          <h3>Where:</h3>
          TBD </div>
      </div>
    </div>
    
  </div>
  <!-- end of main content -->
  
  <div  id="sidebar-second" class="col-md-3" role="complementary">
    <div class="well" id="Jeffrey">
      <h2>Students responsible for the series of videos and online webinars:</h2>
      <p/>
      <img src="./webots/img/jeffrey.jpg" alt="Jeffrey Cheng" class="side"> Jeffrey Cheng is a high school junior who has been doing robotics since the fourth grade at <a href="https://www.stormingrobots.com">Storming Robots</a>. Since then, he has attended several competitions, including Robocup Junior and Satellites Programming - Zero Robotics, with his part often focusing on the software side of the challenge. He, with his partner Julian Lee, won the 3rd Place at the 2020 International RoboCupJunior Maze League held in Australia.  Outside of robotics, Jeffrey enjoys playing viola and a nice game of ultimate frisbee. </div>
    <div class="well" id="Victor">
      <p/>
      <img src="./webots/img/victor.jpg" alt="Victor Hu" class="side"/> Victor Hu is a high school junior. He unearthed his passion in robotics and computer science since his 6th grade ever since joining <a href="https://www.stormingrobots.com">Storming Robots</a>.  He loves to try out robotics competitions with various technological focus. Thus, he has competed in Robocup Junior Rescue Line, Maze, and Soccer. He finally found Maze being the most interesting one. Last summer, he attended the Robocup Junior international competition in Sydney, Australia. Another one of his favorite things is his pet cat, Jasper. </div>
    <div class="well" id="Ethan">
      <p/>
      <img src="./webots/img/ethanwu.jpg" alt="Ethan Wu" class="side"> Ethan is a high school senior, a prolific self-learner, and  possesses highly impressive level in computer science and robotics. At Storming Robots, we called him a mini-professional.   From electronics, hardware to embedded software and web technologies, he has done it all. He recieved awards from the International RobocupJunior Competitions in multiple years. Had has been admitted to UC Berkeley's Electronical Engineering and Computer Science program. <a href="https://ethanwu.dev/" >Take a look of his portfolio</a>. </div>
  </div>
  <!-- end of right side bar content --> 
</div>
<!-- row --> 
</div>
