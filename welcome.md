

<!DOCTYPE html>
<html lang="en">
<head>
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta charset="utf-8">
  <title>Free source code hosting for Git and Mercurial by Bitbucket</title>
  <link rel="icon" type="image/png" href="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/favicon.png">
  <meta id="bb-canon-url" name="bb-canon-url" content="https://bitbucket.org">
  
  
<link rel="stylesheet" href="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/compressed/css/3158bd2eccc1.css" type="text/css" />

  <!--[if lt IE 9]><link rel="stylesheet" href="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/css/aui/aui-ie.css" media="all"><![endif]-->
  <!--[if IE 9]><link rel="stylesheet" href="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/css/aui/aui-ie9.css" media="all"><![endif]-->
  <!--[if IE]><link rel="stylesheet" href="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/css/aui-overrides-ie.css" media="all"><![endif]-->
  <meta name="description" content="Bitbucket is a free code DVCS hosting site for Git and Mercurial. Manage your development with a hosted wiki, issue tracker and source code."/>
  <link rel="search" type="application/opensearchdescription+xml" href="/opensearch.xml" title="Bitbucket" />
  
<!-- Put optimizely as early in the page as possible -->
<script src="//cdn.optimizely.com/js/4079040.js"></script>
<link rel="stylesheet" href="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/compressed/css/047617d7b99a.css" type="text/css" />

</head>
<body class="aui-layout production mkt"
      >
<script type="text/javascript" src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/compressed/js/e98deabf8a2e.js"></script>
<div id="page">
  <div id="wrapper">
    
    <header id="header" role="banner">
      <nav class="aui-header aui-dropdown2-trigger-group" role="navigation">
        <div class="aui-header-inner">
          <div class="aui-header-primary">
            <h1 class="aui-header-logo aui-header-logo-bitbucket">
              <a href="/" class="aui-nav-imagelink">
                <span class="aui-header-logo-device">Bitbucket</span>
              </a>
            </h1>
            <script id="repo-dropdown-template" type="text/html">
  

[[#hasViewed]]
  <div class="aui-dropdown2-section">
    <strong class="viewed">Recently viewed</strong>
    <ul class="aui-list-truncate">
      [[#viewed]]
        <li class="[[#is_private]]private[[/is_private]][[^is_private]]public[[/is_private]] repository">
          <a href="[[url]]" title="[[owner]]/[[name]]" class=" aui-icon-container">
            <img class="repo-avatar size16" src="[[{avatar}]]" alt="[[owner]]/[[name]] avatar"/>
            [[owner]] / [[name]]
          </a>
        </li>
      [[/viewed]]
    </ul>
  </div>
[[/hasViewed]]
[[#hasUpdated]]
<div class="aui-dropdown2-section">
  <strong class="updated">Recently updated</strong>
  <ul class="aui-list-truncate">
    [[#updated]]
    <li class="[[#is_private]]private[[/is_private]][[^is_private]]public[[/is_private]] repository">
      <a href="[[url]]" title="[[owner]]/[[name]]" class=" aui-icon-container">
        <img class="repo-avatar size16" src="[[{avatar}]]" alt="[[owner]]/[[name]] avatar"/>
        [[owner]] / [[name]]
      </a>
    </li>
    [[/updated]]
  </ul>
</div>
[[/hasUpdated]]

</script>
            <ul role="menu" class="aui-nav">
              
                <li>
                  <a href="/plans">
                    Pricing &amp; Signup
                  </a>
                </li>
              
            </ul>
          </div>
          <div class="aui-header-secondary">
            <ul role="menu" class="aui-nav">
              <li>
                <form action="/repo/all" method="get" class="aui-quicksearch">
                  <label for="search-query" class="assistive">owner/repository</label>
                  <input  id="search-query" class="search" type="text" placeholder="owner/repository" name="name">
                </form>
              </li>
              <li>
                <a class="aui-dropdown2-trigger"aria-controls="header-help-dropdown" aria-owns="header-help-dropdown"
                   aria-haspopup="true" data-container="#header .aui-header-inner" href="#header-help-dropdown">
                  <span class="aui-icon aui-icon-small aui-iconfont-help">Help</span><span class="aui-icon-dropdown"></span>
                </a>
                <nav id="header-help-dropdown" class="aui-dropdown2 aui-style-default aui-dropdown2-in-header" aria-hidden="true">
                  <div class="aui-dropdown2-section">
                    <ul>
                      <li><a href="https://confluence.atlassian.com/display/BITBUCKET/bitbucket+Documentation+Home" target="_blank">Documentation</a></li>
                      <li><a href="https://confluence.atlassian.com/display/BITBUCKET/bitbucket+101" target="_blank">Bitbucket 101</a></li>
                      <li><a href="https://confluence.atlassian.com/display/BBKB/Bitbucket+Knowledge+Base+Home" target="_blank">Knowledge Base</a></li>
                    </ul>
                  </div>
                  <div class="aui-dropdown2-section">
                    <ul>
                      <li><a href="https://answers.atlassian.com/tags/bitbucket/" target="_blank">Bitbucket on Atlassian Answers</a></li>
                      <li><a href="/support">Support</a></li>
                    </ul>
                  </div>
                </nav>
              </li>
              
                <li id="user-options">
                  <a href="/account/signin/?next=/" class="aui-nav-link login-link">Log In</a>
                </li>
              
            </ul>
          </div>
        </div>
      </nav>
    </header>
      <header id="account-warning" role="banner"
              class="aui-message-banner warning ">
        <div class="center-content">
          <span class="aui-icon aui-icon-warning"></span>
          <span class="message">
            
          </span>
        </div>
      </header>
    
      <header id="aui-message-bar">
        
      </header>
    
    
    <div id="content" role="main">
      
<div id="homepage" class="marketing-content">
<section class="hero">
    <h2>Plant your code in the cloud. Watch it grow.</h2>

    <p>Unlimited private repositories to collaborate on your code &ndash; Git or Mercurial. Free for 5 users.</p>

    <div class="screenshots">
        <figure class="screenshot-1"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/hero-1.png" alt=""/></figure>
        <figure class="screenshot-2"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/hero-2.png" alt=""/></figure>
        <figure class="screenshot-3"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/hero-3.png" alt=""/></figure>
    </div>
</section>
<!-- end .hero -->

<section class="overviewTour">

<div class="cta">
    <a href="/account/signup/" class="aui-button aui-style aui-button-primary">Sign Up, Free</a>
</div>
<!-- end .cta -->

<div class="tour">
    <ul>
        <!-- set 'data-page' attribute as the query string -->
        <li class="overview" data-page="overview"><a href="#overview"><span class="icon"></span>Why Bitbucket?</a></li>
        <li class="browseSource" data-page="browse_source"><a href="#browse-source"><span class="icon"></span>Browse Source</a></li>
        <li class="inLineCommenting" data-page="inline_commenting"><a href="#in-line-commenting"><span class="icon"></span>Discuss Code</a></li>
        <li class="smallTeams" data-page="small_teams"><a href="#small-teams"><span class="icon"></span>Built for Teams</a></li>
        <li class="jiraUsers" data-page="jira_users"><a href="#jira-users"><span class="icon"></span>For JIRA</a></li>
        <li class="integrations" data-page="integrations"><a href="#integrations"><span class="icon"></span>SourceTree</a></li>
    </ul>
    <div class="arrowWrap"></div>

    <div class="tourWrap">

        <section id="overview" class="tourSection">

            <div class="featuredItem imageRight">
                <div class="featuredText">
                    <h3>Unlimited Private Repositories</h3>

                    <p>
                      Host, manage, and share Git and Mercurial code in the cloud. Free unlimited private repositories for up to 5 developers give teams the flexibility to grow and code without restrictions.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/repo-overview.png" alt=""/></div>
            </div>

            <div class="featuredItem imageLeft">
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/create-repo.png" alt=""/></div>
                <div class="featuredText">
                    <h3>Work as a Team</h3>

                    <p>
                      Built with small teams in mind. Consolidate user management, invite team members, and adjust administrative permissions with Bitbucket Teams. Get your team working as a unit.
                    </p>
                </div>
            </div>

            <div class="featuredItem imageRight">
                <div class="featuredText">
                    <h3>Code Reviews</h3>

                    <p>
                      Pull requests provide an easy way for developers to review changes on a fork or branch. Discuss changes, make modifications and merge the changes. In-line comments on pull requests and individual commits let you gain context of changes by holding discussions right in the source code.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/code-reviews.png" alt=""/></div>
            </div>

            <div class="featuredItem imageLeft last">
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/dvcs-connector.png" alt=""/></div>
                <div class="featuredText">
                    <h3>Built for JIRA</h3>

                    <p>
                      Integrate source code on Bitbucket with issues in JIRA. Connect to JIRA issues from within Bitbucket or use smart commits and transition issues directly from commit messages.
                    </p>
                </div>
            </div>

            <div class="clear"></div>
        </section>
        <!-- end #overview -->

        <section id="browse-source" class="tourSection">
            <div class="featuredItem imageRight">
                <div class="featuredText">
                    <h3>A Home for Your Code</h3>

                    <p>
                      Browse and search your repository from the web. Every commit, directory, file, and line gets a unique URL. Bitbucket is backed up several times a day, so your code stays secure.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/source-diffs.png" alt=""/></div>
            </div>

            <div class="featuredItem imageLeft">
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/source-browser.png" alt=""/></div>
                <div class="featuredText">
                    <h3>Source Browser</h3>

                    <p>
                      Filter your view by branches or tags to learn more about the features your developers are working on. Dive deeper into your code by navigating through your commit history. You can even diff between two commits and view the changes side-by-side.
                    </p>
                </div>
            </div>

            <div class="featuredItem imageRight last">
                <div class="featuredText">
                    <h3>Advanced Tracking</h3>

                    <p>
                      How has a file changed over time? Who modified a specific line of code? Find out more about your source code with features like Blame view and File History.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/advanced-tracking.png" alt=""/></div>
            </div>
            <div class="clear"></div>
        </section>
        <!-- end #browse-source -->

        <section id="in-line-commenting" class="tourSection">
            <div class="featuredItem imageRight">
                <div class="featuredText">
                    <h3>Pull Requests</h3>

                    <p>
                      Pull requests enable your team to contribute code, review changes, and merge them into your main line of development. Discuss the entire set of commits or use in-line comments to deliberate about individual lines of code.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/pull-requests.png" alt=""/></div>
            </div>

            <div class="featuredItem imageLeft">
                <div class="featuredText">
                    <h3>Changeset Comments</h3>

                    <p>
                      If your team doesn't use pull requests, changeset comments are a lightweight method to review code. Maintain code integrity without the formal process.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/changeset-comments.png" alt=""/></div>
            </div>

            <div class="featuredItem imageRight last">
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/compare-repositories.png" alt=""/></div>
                <div class="featuredText">
                    <h3>Compare Anything</h3>

                    <p>
                      Pull requests now compliment repo comparisons. Easily compare two branches or forks and determine whether to pull, discuss, and merge changes into the main code base.
                    </p>
                </div>
            </div>


            <div class="clear"></div>
        </section>
        <!-- end #in-line-commenting -->

        <section id="small-teams" class="tourSection">

            <div class="featuredItem imageRight">
                <div class="featuredText">
                    <h3>Collaborate Seamlessly</h3>

                    <p>
                      Save the headache of going through an account admin to create shared repositories. Select your team as the owner of a repository, and team members will gain access to the repo. Each user can be a part of multiple teams.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/create-repo-2.png" alt=""/></div>
            </div>

            <div class="featuredItem imageLeft">
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/streamlined-admin.png" alt=""/></div>
                <div class="featuredText">
                    <h3>Streamlined Administration</h3>

                    <p>
                      Adding and managing users with Bitbucket Teams is a cinch. Bundle teammates into groups to deftly organize them and manage permissions. Send invitations to onboard new team members whether they're on Bitbucket or not.
                    </p>
                </div>
            </div>

            <div class="featuredItem imageRight last">
                <div class="featuredText">
                    <h3>Priced for Small Teams</h3>

                    <p>
                      Free unlimited private repositories for 5 users leaves your budget untouched. If you need more users, Bitbucket is only $1/user after that!
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/teams.png" alt=""/></div>
            </div>


            <div class="clear"></div>
        </section>
        <!-- end #small-teams -->

        <section id="jira-users" class="tourSection">
            <div class="featuredItem imageRight">
                <div class="featuredText">
                    <h3>A Dev Suite That Works</h3>

                    <p>
                      Your team iterates at a rapid pace, and your tools should move at the same rate, if not faster. The JIRA DVCS Connector integrates Git and Mercurial repositories with JIRA. Track every commit to a bug or development task from within JIRA.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/dvcs-connector.png" alt=""/></div>
            </div>

            <div class="featuredItem imageLeft">
                <div class="featuredText">
                    <h3>Map Repos to JIRA</h3>

                    <p>
                      Link commits to JIRA simply by referencing issue keys in commit messages. Issue keys that are in commit messages direct you to your JIRA issues from within Bitbucket.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/link-to-jira.png" alt=""/></div>
            </div>

            <div class="featuredItem imageRight last">
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/work-smarter.png" alt=""/></div>
                <div class="featuredText">
                    <h3>Work Smarter</h3>

                    <p>
                      Transition JIRA issues straight from a commit message. Save time and avoid context switching with smart commits.
                    </p>
                </div>
            </div>

            <div class="clear"></div>
        </section>
        <!-- end #jira-users -->

        <section id="integrations" class="tourSection">
            <div class="featuredItem imageRight">
                <div class="featuredText">
                    <h3>DVCS for Everyone</h3>

                    <p>
                      <a href="http://sourcetreeapp.com/" target="_blank">SourceTree</a> is our <strong>free</strong> Mac client for Git
                      and Mercurial version control systems. Learning and using DVCS is easy with SourceTree.
                    </p>
                </div>
                <div class="featuredImage sourcetree"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/sourcetree-logo.png" alt=""/></div>
            </div>

            <div class="featuredItem imageLeft">
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/sourcetree-clone.png" alt=""/></div>
                <div class="featuredText">
                    <h3>Clone Repos with One Click</h3>

                    <p>
                      Clone repositories in seconds with the "Clone in SourceTree" button on every repository page. One click gets your desktop configured and ready to work on your code.
                    </p>
                </div>
            </div>

            <div class="featuredItem imageRight last">
                <div class="featuredText">
                    <h3>Get out of the Command Line</h3>

                    <p>
                      Commit, merge, cherry-pick, stash and many more commands are all available in SourceTree. Feature-packed for both novice and advanced users.
                    </p>
                </div>
                <div class="featuredImage"><img src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/marketing/sourcetree.png" alt=""/></div>
            </div>            

            <div class="clear"></div>
        </section>
        <!-- end #integrations -->

    </div>
    <!-- end .tourWrap -->

</div>
<!-- end .tour -->

<section class="teams">
    <h4>Over 39,900 teams use Bitbucket to collaborate on code.</h4>
</section>

<section class="openSource">
    <h4>Check out some open source repositories we host</h4>
    <ul class="repos clearfix">
      <li><a href="https://bitbucket.org/pypy/pypy/overview" class="repo pypy"><div class="circle"></div>Pypy</a></li>
      <li><a href="https://bitbucket.org/mchaput/whoosh/overview" class="repo whoosh"><div class="circle"></div>Whoosh</a></li>
      <li><a href="https://bitbucket.org/birkenfeld/pygments-main/overview" class="repo pygments"><div class="circle"></div>Pygments</a></li>
      <li><a href="https://bitbucket.org/tortoisehg/thg/overview" class="repo tortoisehg"><div class="circle"></div>TortoiseHg</a></li>
      <li><a href="https://bitbucket.org/thomaswaldmann/moin-2.0" class="repo moinmoin"><div class="circle"></div>MoinMoin</a></li>
      <li><a href="https://bitbucket.org/birkenfeld/sphinx" class="repo sphinx"><div class="circle"></div>Sphinx</a></li>
      <li><a href="https://bitbucket.org/rude/love" class="repo love"><div class="circle"></div>L&#214VE</a></li>
    </ul>
</section>

<div class="cta clear">
    <a href="/account/signup/" class="aui-button aui-style aui-button-primary">Sign Up, Free</a>
</div>
<!-- end .cta -->

</section>
<!-- end .overviewTour -->
</div>

    </div>
  </div>
  <footer id="footer" role="contentinfo">
    <section class="footer-body">
      <ul>
        <li><a href="http://blog.bitbucket.org">Blog</a></li>
        <li><a href="//bitbucket.org/site/master/issues/new">Report a Bug</a></li>
        <li><a href="/support">Support</a></li>
        <li><a href="http://confluence.atlassian.com/display/BITBUCKET">Documentation</a></li>
        <li><a href="http://confluence.atlassian.com/x/IYBGDQ">API</a></li>
        <li><a href="http://groups.google.com/group/bitbucket-users">Forum</a></li>
        <li><a href="http://status.bitbucket.org/">Server Status</a></li>
        <li><a href="http://www.atlassian.com/hosted/terms.jsp">Terms of Service</a></li>
        <li><a href="http://www.atlassian.com/about/privacy.jsp">Privacy Policy</a></li>
      </ul>
      <ul>
        <li><a href="http://git-scm.com/">Git 1.7.10.3</a></li>
        <li><a href="http://mercurial.selenic.com/">Mercurial 2.2.2</a></li>
        <li><a href="https://www.djangoproject.com/">Django 1.3.1</a></li>
        <li><a href="http://www.python.org/">Python 2.7.3 </a></li>
        <li><a href="#">e59145a82bac / 10b78d65bc84 @ bitbucket21</a></li>
      </ul>
    </section>
  </footer>
</div>

<script type="text/javascript" src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/compressed/js/175a81fc55bf.js"></script>

<!-- This script exists purely for the benefit of our selenium tests -->
<script>
  setTimeout(function () {
    BB.JsLoaded = true;
  }, 3000);
</script>



<script>
  (function (window) {
    BB.images = {
      invitation: 'https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/icons/fugue/card_address.png',
      noAvatar: 'https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/img/default_avatar/16/user_blue.png'
    };
    BB.user = {"isKbdShortcutsEnabled": true, "isSshEnabled": false, "isAuthenticated": false};
    BB.repo || (BB.repo = {});
    
    window.setInterval(BB.localize, 60 * 1000);
    BB.localize();

  })(window);
</script>


<script>
    // Bitbucket Google Analytics
    // NOTE: these will not fire in development. In debug mode it just logs them to console.
    (function (window) {
        // Track the main pageview to the Bitbucket GA account.
        BB.gaqPush(['_trackPageview']);
        // Track the main pageview to the Atlassian GA account.
        BB.gaqPush(['atl._trackPageview']);

        


        

        // Include GA commands from sub-templates
        
// Use Google Analytics to track a homepage view
BB.gaqPush(['atl._trackPageview', '/homepage/']);


        (function () {
            var ga = document.createElement('script');
            ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
            ga.setAttribute('async', 'true');
            document.documentElement.firstChild.appendChild(ga);
        }());
    })(window);
</script>



<script type="text/javascript" src="https://dwz7u9t8u8usb.cloudfront.net/m/10b78d65bc84/compressed/js/baf06ab1c96a.js"></script>

</body>
</html>
