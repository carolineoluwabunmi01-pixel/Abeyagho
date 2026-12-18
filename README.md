xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html>
<html b:version='2' class='v2' expr:dir='data:blog.languageDirection'
      xmlns='http://www.w3.org/1999/xhtml'
      xmlns:b='http://www.google.com/2005/gml/b'
      xmlns:data='http://www.google.com/2005/gml/data'
      xmlns:expr='http://www.google.com/2005/gml/expr'>
<head>
  <meta content='width=device-width, initial-scale=1' name='viewport'/>
  <meta content='IE=edge' http-equiv='X-UA-Compatible'/>
  <b:include data='blog' name='all-head-content'/>
  <title><data:blog.pageTitle/></title>
  <b:skin><![CDATA[
    :root{--navy:#071b3a;--blue:#0d55a5;--bright:#1675d1;--sky:#eaf3fc;--ink:#172235;--muted:#687589;--line:#e4eaf1;--paper:#fff;--wash:#f5f8fc;--gold:#f0b84b}
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{margin:0;background:var(--wash);color:var(--ink);font:16px/1.65 Arial,Helvetica,sans-serif}
    a{color:var(--blue);text-decoration:none}
    a:hover{color:var(--bright)}
    img{max-width:100%;height:auto}
    .site-top{background:var(--navy);color:#dce9f8;font-size:12px;letter-spacing:.04em}
    .top-inner,.mast-inner,.nav-inner,.page-wrap,.footer-inner{max-width:1180px;margin:0 auto;padding-left:22px;padding-right:22px}
    .top-inner{height:34px;display:flex;align-items:center;justify-content:space-between;gap:12px}
    .top-note{opacity:.9}
    .top-date{color:#b7cbe4}
    .masthead{background:#fff;border-bottom:1px solid var(--line)}
    .mast-inner{min-height:112px;display:flex;align-items:center;justify-content:space-between;gap:25px;padding-top:18px;padding-bottom:18px}
    .brand{display:flex;align-items:center;gap:14px;min-width:0}
    .brand-mark{width:58px;height:58px;border-radius:12px;background:linear-gradient(145deg,#0b2a55,#1478cf);display:grid;place-items:center;color:#fff;font-weight:900;font-size:22px;letter-spacing:-2px;box-shadow:0 8px 20px #0b39701c;flex:none}
    .brand-name{font-size:27px;line-height:1.1;font-weight:900;letter-spacing:-1.1px;color:var(--navy);margin:0}
    .brand-name span{color:var(--blue)}
    .brand-tag{font-size:11px;text-transform:uppercase;letter-spacing:.18em;color:#748198;margin-top:7px}
    .mast-ad{border-left:3px solid var(--gold);padding:4px 0 4px 14px;color:#617087;font-size:12px;max-width:260px;line-height:1.45}
    .mast-ad strong{display:block;color:var(--navy);font-size:13px;margin-bottom:3px}
    .main-nav{background:var(--blue);color:white;box-shadow:0 4px 12px #092c551c}
    .nav-inner{display:flex;align-items:center;min-height:49px;gap:0;overflow-x:auto;white-space:nowrap}
    .nav-inner a{color:#fff;font-size:12px;font-weight:800;letter-spacing:.07em;text-transform:uppercase;padding:15px 15px;display:block}
    .nav-inner a:first-child{padding-left:0}
    .nav-inner a:hover{background:#ffffff18}
    .nav-search{margin-left:auto!important;padding-right:0!important}
    .ticker{background:#fff;border-bottom:1px solid var(--line)}
    .ticker-inner{max-width:1180px;margin:auto;padding:10px 22px;display:flex;gap:12px;align-items:center;font-size:12px}
    .ticker-label{background:#eaf2fc;color:#0b4f9c;font-weight:900;letter-spacing:.1em;text-transform:uppercase;padding:4px 8px;border-radius:3px;flex:none}
    .ticker-copy{color:#536177}
    .page-wrap{padding-top:28px;padding-bottom:48px}
    .welcome{background:linear-gradient(115deg,#071b3a 0%,#0d4f97 68%,#1475c9 100%);border-radius:10px;padding:34px 38px;color:#fff;margin-bottom:28px;position:relative;overflow:hidden}
    .welcome:after{content:"";position:absolute;width:250px;height:250px;border:1px solid #ffffff20;border-radius:50%;right:-70px;top:-105px;box-shadow:0 0 0 28px #ffffff08,0 0 0 58px #ffffff06}
    .eyebrow{font-size:10px;font-weight:900;letter-spacing:.2em;text-transform:uppercase;color:#b9d9fb;margin-bottom:10px}
    .welcome h1{font-size:clamp(28px,4vw,42px);line-height:1.12;letter-spacing:-1.3px;max-width:680px;margin:0 0 12px;font-weight:900}
    .welcome p{font-size:15px;color:#e0edfb;max-width:700px;margin:0}
    .welcome-links{display:flex;gap:10px;flex-wrap:wrap;margin-top:20px}
    .welcome-links a{display:inline-block;border-radius:4px;padding:9px 14px;background:#fff;color:#0a3b73;font-size:11px;font-weight:900;text-transform:uppercase;letter-spacing:.07em}
    .welcome-links a.secondary{background:#ffffff16;color:#fff;border:1px solid #ffffff55}
    .content-grid{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:28px;align-items:start}
    .section-heading{display:flex;align-items:center;justify-content:space-between;border-bottom:2px solid var(--navy);margin:0 0 18px;padding:0 0 9px;gap:12px}
    .section-heading h2{font-size:17px;line-height:1.2;text-transform:uppercase;letter-spacing:.06em;color:var(--navy);margin:0;font-weight:900}
    .section-heading span{font-size:10px;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:.1em}
    .story-list{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:20px}
    .story-card{background:#fff;border:1px solid var(--line);border-radius:7px;overflow:hidden;min-width:0;box-shadow:0 4px 16px #0c2e5510}
    .story-image{display:block;background:#e6edf5;aspect-ratio:16/9;overflow:hidden}
    .story-image img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .35s}
    .story-card:hover .story-image img{transform:scale(1.025)}
    .story-content{padding:16px 17px 18px}
    .story-kicker{font-size:10px;color:var(--blue);font-weight:900;letter-spacing:.12em;text-transform:uppercase;margin-bottom:7px}
    .story-title{font-size:19px;line-height:1.28;letter-spacing:-.35px;font-weight:800;margin:0 0 9px;color:var(--navy)}
    .story-title a{color:inherit}
    .story-title a:hover{color:var(--blue)}
    .story-excerpt{font-size:13px;color:#647187;line-height:1.6;margin:0 0 12px}
    .read-more{font-size:10px;text-transform:uppercase;letter-spacing:.1em;font-weight:900}
    .post-page{background:#fff;border:1px solid var(--line);border-radius:8px;padding:28px}
    .post-page .story-title{font-size:clamp(26px,4vw,38px);line-height:1.16;margin-bottom:12px}
    .post-meta{font-size:11px;color:#7b8798;margin-bottom:20px}
    .post-body{font-size:16px;line-height:1.85;color:#26364c;overflow-wrap:anywhere}
    .post-body img{border-radius:6px}
    .post-body h2,.post-body h3{color:var(--navy);line-height:1.3}
    .post-body blockquote{border-left:4px solid var(--blue);margin:20px 0;padding:10px 18px;background:var(--sky);color:#38516e}
    .post-labels{margin-top:24px;padding-top:15px;border-top:1px solid var(--line);font-size:12px}
    .post-labels a{display:inline-block;background:var(--sky);padding:4px 8px;border-radius:3px;margin:3px}
    .sidebar-box{background:#fff;border:1px solid var(--line);border-radius:7px;padding:18px;margin-bottom:18px}
    .sidebar-title{font-size:13px;text-transform:uppercase;letter-spacing:.09em;color:var(--navy);font-weight:900;border-bottom:2px solid var(--blue);padding-bottom:9px;margin:0 0 13px}
    .about-blurb{font-size:13px;color:#647187;margin:0}
    .category-links{list-style:none;margin:0;padding:0}
    .category-links li{border-bottom:1px solid var(--line)}
    .category-links li:last-child{border:0}
    .category-links a{display:flex;justify-content:space-between;padding:8px 0;font-size:13px;font-weight:700;color:#43536b}
    .category-links a:after{content:"âº";font-size:18px;color:var(--blue);line-height:1}
    .search-form{display:flex;gap:6px}
    .search-form input{min-width:0;flex:1;border:1px solid #dce4ee;border-radius:4px;padding:10px;font-size:13px}
    .search-form button{border:0;border-radius:4px;background:var(--blue);color:white;padding:0 12px;font-weight:800}
    .pager{display:flex;justify-content:space-between;gap:10px;margin-top:24px}
    .pager a{background:#fff;border:1px solid var(--line);padding:9px 13px;border-radius:4px;font-size:11px;font-weight:900;text-transform:uppercase}
    .site-footer{background:var(--navy);color:#b7c8dc}
    .footer-inner{padding-top:32px;padding-bottom:28px;display:grid;grid-template-columns:1.5fr 1fr 1fr;gap:28px}
    .footer-brand{color:#fff;font-size:20px;font-weight:900;margin-bottom:8px}
    .footer-inner h3{color:#fff;font-size:11px;text-transform:uppercase;letter-spacing:.12em;margin:3px 0 10px}
    .footer-inner p,.footer-inner a{font-size:12px;color:#b7c8dc}
    .footer-links{display:grid;gap:6px}
    .copyright{border-top:1px solid #ffffff20;text-align:center;padding:13px 20px;font-size:11px;color:#90a7c2}
    .empty-state{background:#fff;padding:25px;border:1px solid var(--line);border-radius:7px;color:var(--muted)}
    @media(max-width:850px){.content-grid{grid-template-columns:1fr}.sidebar{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.sidebar-box{margin:0}.mast-ad{display:none}}
    @media(max-width:600px){.top-inner,.mast-inner,.nav-inner,.page-wrap,.footer-inner{padding-left:15px;padding-right:15px}.top-inner{font-size:10px}.mast-inner{min-height:88px}.brand-mark{width:46px;height:46px;font-size:18px}.brand-name{font-size:22px}.brand-tag{font-size:9px;letter-spacing:.12em}.nav-inner{min-height:45px}.nav-inner a{padding:14px 11px;font-size:10px}.nav-inner a:first-child{padding-left:0}.ticker-inner{padding:9px 15px}.welcome{padding:25px 22px;margin-bottom:20px}.welcome h1{font-size:30px}.welcome p{font-size:13px}.page-wrap{padding-top:18px}.story-list{grid-template-columns:1fr;gap:14px}.story-card{display:grid;grid-template-columns:38% 1fr}.story-image{aspect-ratio:1/1;min-height:140px}.story-content{padding:12px}.story-title{font-size:16px}.story-excerpt{font-size:12px}.post-page{padding:18px}.sidebar{grid-template-columns:1fr}.footer-inner{grid-template-columns:1fr;gap:16px}}
  ]]></b:skin>
</head>
<body>
  <div class='site-top'>
    <div class='top-inner'>
      <span class='top-note'>NEWS Â· CULTURE Â· ENTERTAINMENT Â· MEDIA</span>
      <span class='top-date'>Stories from Owo to the wider world</span>
    </div>
  </div>
  <header class='masthead'>
    <div class='mast-inner'>
      <a class='brand' expr:href='data:blog.homepageUrl'>
        <span class='brand-mark'>AM</span>
        <span>
          <span class='brand-name'>Abeyagho <span>Multimedia</span></span>
          <span class='brand-tag'>Rooted in culture. Reporting the world.</span>
        </span>
      </a>
      <div class='mast-ad'><strong>YOUR STORIES. YOUR CULTURE.</strong>Independent storytelling, community voices and creative media from Owo and beyond.</div>
    </div>
  </header>
  <nav class='main-nav'>
    <div class='nav-inner'>
      <a expr:href='data:blog.homepageUrl'>Home</a>
      <a href='/search/label/News'>News</a>
      <a href='/search/label/Owo'>Owo</a>
      <a href='/search/label/Culture'>Culture</a>
      <a href='/search/label/Entertainment'>Entertainment</a>
      <a href='/search/label/Music'>Music</a>
      <a href='/search/label/Interviews'>Interviews</a>
      <a href='/p/about.html'>About</a>
      <a class='nav-search' href='/search'>Search</a>
    </div>
  </nav>
  <div class='ticker'>
    <div class='ticker-inner'><span class='ticker-label'>ABEYAGHO BRIEF</span><span class='ticker-copy'>Covering the stories, people and traditions shaping our communities.</span></div>
  </div>

  <main class='page-wrap'>
    <b:if cond='data:blog.pageType == &quot;index&quot;'>
      <section class='welcome'>
        <div class='eyebrow'>The voice of our stories</div>
        <h1>Stories that connect us to our roots.</h1>
        <p>From Owo to the wider Yoruba world and beyond, Abeyagho Multimedia tells the stories of our people, our culture and the moments shaping our communities.</p>
        <div class='welcome-links'>
          <a href='/search/label/News'>Explore the newsroom</a>
          <a class='secondary' href='/p/about.html'>About Abeyagho</a>
        </div>
      </section>
    </b:if>

    <div class='content-grid'>
      <section class='main-column'>
        <b:section id='main' class='main' maxwidgets='1' showaddelement='no'>
          <b:widget id='Blog1' locked='true' title='Stories' type='Blog' version='2' visible='true'>
            <b:includable id='main' var='top'>
              <div class='section-heading'>
                <h2><b:if cond='data:blog.pageType == &quot;index&quot;'>Latest Stories<b:else/>From the newsroom</b:if></h2>
                <span>Abeyagho Multimedia</span>
              </div>
              <div class='story-list'>
                <b:loop values='data:posts' var='post'>
                  <article class='story-card'>
                    <b:if cond='data:post.thumbnailUrl'>
                      <a class='story-image' expr:href='data:post.url'><img expr:src='data:post.thumbnailUrl' expr:alt='data:post.title' loading='lazy'/></a>
                    <b:else/>
                      <a class='story-image' expr:href='data:post.url' aria-label='Read story'><span style='display:grid;place-items:center;height:100%;color:#7390b1;font-weight:900;letter-spacing:.12em'>ABEYAGHO</span></a>
                    </b:if>
                    <div class='story-content'>
                      <div class='story-kicker'>
                        <b:if cond='data:post.labels'><b:loop values='data:post.labels' var='label'><a expr:href='data:label.url'><data:label.name/></a><b:if cond='data:label.isLast != &quot;true&quot;'> Â· </b:if></b:loop><b:else/>Latest report</b:if>
                      </div>
                      <h2 class='story-title'><a expr:href='data:post.url'><data:post.title/></a></h2>
                      <div class='post-meta'><data:post.author/> <span> Â· </span><data:post.timestamp/></div>
                      <b:if cond='data:blog.pageType == &quot;item&quot; or data:blog.pageType == &quot;static_page&quot;'>
                        <div class='post-body'><data:post.body/></div>
                        <b:if cond='data:post.labels'>
                          <div class='post-labels'><strong>Filed under:</strong> <b:loop values='data:post.labels' var='label'><a expr:href='data:label.url'><data:label.name/></a></b:loop></div>
                        </b:if>
                      <b:else/>
                        <p class='story-excerpt'><data:post.snippet/></p>
                        <a class='read-more' expr:href='data:post.url'>Read full story â</a>
                      </b:if>
                    </div>
                  </article>
                </b:loop>
              </div>
              <div class='pager'>
                <b:if cond='data:newerPageUrl'><a expr:href='data:newerPageUrl'>â Newer stories</a><b:else/><span></span></b:if>
                <b:if cond='data:olderPageUrl'><a expr:href='data:olderPageUrl'>Older stories â</a></b:if>
              </div>
            </b:includable>
          </b:widget>
        </b:section>
      </section>

      <aside class='sidebar'>
        <div class='sidebar-box'>
          <h3 class='sidebar-title'>About Abeyagho</h3>
          <p class='about-blurb'>Abeyagho Multimedia is a Nigerian media and content platform based in Owo, Ondo State. We document news, culture, entertainment, people and experiences, with a strong commitment to Owo heritage and the wider Yoruba world.</p>
        </div>
        <div class='sidebar-box'>
          <h3 class='sidebar-title'>Explore Sections</h3>
          <ul class='category-links'>
            <li><a href='/search/label/News'>News &amp; Current Affairs</a></li>
            <li><a href='/search/label/Owo'>Owo Community</a></li>
            <li><a href='/search/label/Culture'>Culture &amp; Heritage</a></li>
            <li><a href='/search/label/Entertainment'>Entertainment</a></li>
            <li><a href='/search/label/Music'>Music</a></li>
            <li><a href='/search/label/Interviews'>Interviews &amp; Profiles</a></li>
            <li><a href='/search/label/Media'>Media &amp; Production</a></li>
          </ul>
        </div>
        <div class='sidebar-box'>
          <h3 class='sidebar-title'>Find a Story</h3>
          <form action='/search' class='search-form' method='get'>
            <input name='q' placeholder='Search the newsroom...' type='text'/>
            <button type='submit'>Go</button>
          </form>
        </div>
        <div class='sidebar-box'>
          <h3 class='sidebar-title'>Our Focus</h3>
          <p class='about-blurb'>Rooted in Owo. Open to the world. We believe local stories deserve thoughtful reporting, strong visuals and a place in the wider conversation.</p>
        </div>
      </aside>
    </div>
  </main>

  <footer class='site-footer'>
    <div class='footer-inner'>
      <div>
        <div class='footer-brand'>Abeyagho Multimedia</div>
        <p>News Â· Culture Â· Entertainment Â· Media</p>
        <p>Rooted in Owo. Open to the world.</p>
      </div>
      <div>
        <h3>Explore</h3>
        <div class='footer-links'>
          <a href='/search/label/News'>Latest News</a>
          <a href='/search/label/Culture'>Culture &amp; Heritage</a>
          <a href='/search/label/Entertainment'>Entertainment</a>
          <a href='/search/label/Interviews'>Interviews &amp; Profiles</a>
        </div>
      </div>
      <div>
        <h3>About &amp; Contact</h3>
        <div class='footer-links'>
          <a href='/p/about.html'>About Us</a>
          <a href='/p/contact.html'>Contact</a>
          <a href='/p/advertise.html'>Advertise</a>
        </div>
      </div>
    </div>
    <div class='copyright'>Â© <data:blog.title/> Â· All rights reserved.</div>
  </footer>
</body>
</html>
