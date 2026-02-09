<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>My Portfolio — zerox</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css"rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>
  <style>
    :root{
      --mint:#52e4cc;
      --dark:#222;
      --muted:#ceeee1;
    }
    body{
      font-family:system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;
      color:var(--dark);
      background:#d5ede3;[]-[[]]
    }
    .topbar{
      background:#111318;
      color:#fff;
      padding:.45rem 1rem;
    }
    .navbar-brand{color:#fff!important;font-weight:600;}
    .hero{
      background:linear-gradient(180deg,var(--mint) 0%,#d7e652 100%);
      padding:4rem 0 2.5rem;
      text-align:center;
    }
    .hero .avatar{
      width:110px;
      height:110px;
      object-fit:cover;
      border-radius:50%;
      border:6px solid rgba(253, 0, 0, 0.9);
      box-shadow:0 6px 18px rgba(185, 9, 9, 0.12);
      margin:0 auto 1rem;
      background:#dae964;
    }
    .hero h1{font-size:1.9rem;margin-bottom:.25rem;font-weight:700;}
    .hero p.lead{margin-bottom:1rem;color:rgba(0,0,0,0.6);}
    .about{padding:1.25rem 0 1.25rem;color:rgba(0,0,0,0.65);}
    .skills{
      padding:1.25rem 0;
      display:flex;
      justify-content:center;
      gap:2rem;
      align-items:center;
    }
    .skill-item{text-align:center;min-width:100px;}
    .skill-item i{font-size:1.35rem;display:block;margin-bottom:.35rem;}
    .projects-band{
      background:var(--mint);
      padding:2rem 0;
    }
    .project-card{
      border:1px solid rgba(235, 224, 16, 0.06);
      border-radius:.45rem;
      padding:1rem;
      background:#d8eb78;
      min-height:120px;
    }
    .project-card h6{font-weight:700;margin-bottom:.4rem;}
    .contact{padding:2.25rem 0;}
    footer{padding:1rem 0;color:var(--muted);text-align:center;}
    @media (max-width:576px){
      .hero{padding:2.5rem 1rem;}
      .avatar{width:92px;height:92px;}
    }
  </style>
</head>
<body>
  <nav class="topbar">
    <div class="container d-flex justify-content-between align-items-center">
      <a class="navbar-brand" href="#">MyPortfolio</a>
      <div class="d-none d-md-flex gap-3">
        <a class="text-white text-decoration-none" href="#home">Home</a>
        <a class="text-white text-decoration-none" href="#about">About</a>
        <a class="text-white text-decoration-none" href="#skills">Skills</a>
        <a class="text-white text-decoration-none" href="#projects">Projects</a>
        <a class="text-white text-decoration-none" href="#contact">Contact</a>
      </div>
    </div>
  </nav>
  <section id="home" class="hero">
    <div class="container">
      <img src="https://i.pinimg.com/736x/1b/e2/e3/1be2e3544e38a9dcbac159be179bd3a7.jpg" alt="Online image"style="width:150px; height:150px; border-radius:50%;">

      <h1>Hiii, Zerox is here !!</h1>
      <p class="lead"> A  passionate Code Crafter |  web developer </p>
      <a href="#contact" class="btn btn-light btn-sm shadow-sm">Contact Me</a>
      <div class="about container mt-3" id="about">
        <p class="mb-0">I'm a creative code crafter as well a web developer - advanced and user-friendly websites using HTML, CSS, JavaScript and Bootstrap.</p>
      </div>
    </div>
  </section>
  <section id="skills" class="container text-center mt-4">
    <h5 class="mb-3">AOI</h5>
    <div class="skills flex-wrap">
      <div class="skill-item">
        <i class="fa-solid fa-code"></i>
        <div class="small">HTML / CSS</div>
      </div>
      <div class="skill-item">
        <i class="fa-brands fa-bootstrap"></i>
        <div class="small">Bootstrap</div>
      </div>
      <div class="skill-item">
        <i class="fa-brands fa-js"></i>
        <div class="small">JavaScript</div>
      </div>  
      <div class="skill-item">
  <i class="fa-solid fa-code"></i>
  <div class="small">Code Crafter</div>
</div>

    </div>
  </section>
  <section id="projects" class="projects-band mt-4">
    <div class="container">
      <h5 class="text-center mb-4">My Projects</h5>
      <div class="row g-3">
        <div class="col-md-4">
          <div class="project-card">
            <h6>Project 1 — Portfolio Website</h6>
            <p class="mb-0 small">A responsive personal portfolio site using HTML, CSS, and Bootstrap.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="project-card">
            <h6>Project 2 — To-Do App</h6>
            <p class="mb-0 small">A JavaScript app for managing tasks with a clean Bootstrap interface.</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="project-card">
            <h6>Project 3 — Weather App</h6>
            <p class="mb-0 small">A weather forecasting web app.</p>
          </div>
        </div>
      </div>
    </div>
  </section>
  <section id="contact" class="container contact">
    <div class="row justify-content-center">
      <div class="col-lg-8">
        <h5 class="text-center mb-3">Contact Me</h5>
        <form>
          <div class="mb-3">
            <label class="form-label">Name</label>
            <input class="form-control" type="text" placeholder="Your name">
          </div>
          <div class="mb-3">
            <label class="form-label"> Email</label>
            <input class="form-control" type="email" placeholder="you@example.com">
          </div>
          <div class="mb-3">
            <label class="form-label">Message</label>
            <textarea class="form-control" rows="4" placeholder="Write your message"></textarea>
          </div>
          <button type="submit" class="btn btn-primary w-100">Send</button>
        </form>
      </div>
    </div>
  </section>
  <footer>
  <div class="container">
    
      <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Footer Example</title>

<style>
.footer-text {
  color: #00bcd4;             /* 🔹 text color (you can change it) */
  font-family: 'Poppins', sans-serif;
  font-size: 14px;
  text-align: center;         /* center me text */
  margin-top: 30px;
}
</style>
</head>
<body>


  <!-- Footer -->
<p class="footer-text">
  <small>© <span id="year"></span> Zerox — Built with HTML, CSS & Bootstrap</small>
</p> Zerox — Built with HTML, CSS & Bootstrap</small>
</p>

<!-- Auto year script -->
<script>
  document.getElementById("year").textContent = new Date().getFullYear();
</script>

</body>
</html>
