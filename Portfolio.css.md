/*Bar Home,... */

*{
    padding: 0;
    margin: 0;
    text-decoration: none;
    list-style: none;
    box-sizing: border-box;
  }
  body{
    font-family: Built Titling;
  }
  nav{
    background: #000000;
    height: 80px;
    width: 100%;
  }
  label.logo{
    color: white;
    font-size: 35px;
    line-height: 80px;
    padding: 0 100px;
    font-weight: bold;
  }
  nav ul{
    float: right;
    margin-right: 20px;
  }
  nav ul li{
    display: inline-block;
    line-height: 80px;
    margin: 0 5px;
  }
  nav ul li a{
    color: white;
    font-size: 17px;
    padding: 7px 13px;
    border-radius: 3px;
    text-transform: uppercase;
  }
  a.active,a:hover{
  
    transition: .5s;
  }
  .checkbtn{
    font-size: 30px;
    color: white;
    float: right;
    line-height: 80px;
    margin-right: 40px;
    cursor: pointer;
    display: none;
  }
  #check{
    display: none;
  }
  @media (max-width: 952px){
    label.logo{
      font-size: 30px;
      padding-left: 50px;
    }
    nav ul li a{
      font-size: 16px;
    }
  }
  @media (max-width: 858px){
    .checkbtn{
      display: block;
    }
    ul{
      position: fixed;
      width: 100%;
      height: 100vh;
      background: #2c3e50;
      top: 80px;
      left: -100%;
      text-align: center;
      transition: all .5s;
    }
    nav ul li{
      display: block;
      margin: 50px 0;
      line-height: 30px;
    }
    nav ul li a{
      font-size: 20px;
    }
    a:hover,a.active{
      background: none;
      color: #000000;
    }
    #check:checked ~ ul{
      left: 0;
    }
  }
  section{
    background: url(bg1.jpg) no-repeat;
    background-size: cover;
    height: calc(100vh - 80px);
  }
    /*Bar Home,... */
  
    /*Gradient Bg */
  
    @import "https://fonts.googleleapis.com/css?family+Lato:100";
  

    html{
      font-size: 10px;
      font-family: Built Titling;
    }
    
    section{
      font-weight: 100;
      height: 100vh;
      color: rgb(255, 240, 240);
      background-size: 400% 400%;
      position: relative;
      animation: change 10s ease-in-out infinite;
    }
  
    
    @keyframes change {
       0%{
            background-position: 0 50%;
       }
       50%{
         background-position: 100% 50%;
       }
       100%{
         background-position: 0 50%;
        }
    }
  
  
  body,
  html {
  
      background: linear-gradient(-45deg, #b1b1b1, #555555);
      font-weight: 100;
    height: 100vh;
    color: aliceblue;
    background-size: 400% 400%;
    position: relative;
    animation: change 5s ease-in-out infinite;
  }
  
    /*Gradient Bg */

    a.button3 {
      background: #F85E6A;
      padding: 15px 20px;
      display: inline-block;
      text-decoration: none;
      color: white;
      position: absolute;
      font-size: 13px;
      top: -5px;
      left: 160px;
      right: 0;
      width: 100px;
      margin: auto;
      text-transform: uppercase;
      -webkit-transform: translateY(20px);
              transform: translateY(20px);
      -webkit-transition: all .3s ease-in-out;
      transition: all .3s ease-in-out;
    }