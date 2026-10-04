HOW AN UPDATE REACHES THE LIVE NEEDPEDIA SITE
A plain-language explainer for volunteers, developers and AI assistants

Written 3 October 2026 by reading the public Needpedia code (the code last
changed 11 September 2026, commit 26563af).
Status: DRAFT. Items marked CONFIRM are questions waiting on Murtaza,
Needpedia's lead developer, and may change.

WHO THIS IS FOR
Anyone who has wondered why getting a change onto needpedia.org involves so
many steps, or who wants to help make it faster.

THE SHORT VERSION
A change is written, reviewed, tried out on a practice copy of the site
(called staging), and then delivered to the real site (called production).
The delivery is done by a tool called Capistrano, which copies the code to
the server and switches the live site over to it.

THE "5 COPIES" ON THE SERVER
Each delivery goes into a new dated folder on the server, and the live site
points at the newest folder. The server keeps the 5 newest folders and
deletes older ones. This is set by the line "keep_releases, 5" in
config/deploy.rb. If an update breaks the site, going back means pointing
the live site at the previous folder, which takes seconds.

WHAT THE CODE FILES SHOW
1. Delivery uses Capistrano. Murtaza recommends keeping it: it was already
   in use before anything else, and it handles version tracking and
   going back after a bad update.
2. Docker is separate. The Docker files exist so a volunteer can run a
   private copy of Needpedia on their own computer. Docker is not used to
   update the live site.
3. The staging settings file and the production settings file point at the
   same server address, each with its own folder on it. CONFIRM: is staging
   a separate machine or the same one?
4. Which folder an update goes into is controlled by a line in
   config/deploy.rb that has to be switched by hand. Right now the staging
   line is on and the production line is switched off with a "#".
5. A GitHub robot (the file .github/workflows/deploy.yml) delivers
   automatically when code is pushed to a branch named staging-deploy. Its
   step is labeled "Deploy to Production" and runs the production command,
   even though the branch name says staging. CONFIRM: does a push to that
   branch update staging or the live site?
6. That robot is the only automatic one. The code has 51 test files, but
   nothing runs them automatically when a contribution is sent in. CONFIRM:
   do the tests pass today?
7. The flow chart in the repo (Volunteer Dev Flow Chart.png) shows a
   volunteer sending a contribution to the staging branch, a review, then
   staging moving to a production branch, then needpedia.org. CONFIRM:
   which branch is the real source of what goes live, master, staging or
   production?
8. A file named "Devops Documentation" describes an automatic extra-servers
   setup with a load balancer. CONFIRM: is that still how the site runs?

WHY IT FEELS COMPLICATED
Each step exists so a broken change gets caught before real people see it.
The extra confusion comes from the points above: two settings files that
look alike, a hand-switched line, and a robot whose label and branch name
disagree. That is a documentation and tidiness problem, not a sign the
approach is wrong.

IDEAS FOR MAKING REVIEW AND DELIVERY FASTER (NOT DECIDED)
The goal is that the lead developer is never the bottleneck as more
contributions arrive. Each idea is described by what it changes:
- A robot runs the tests on every contribution, so the reviewer sees a
  green check or a red X before opening anything.
- An AI reads each contribution first and writes a plain summary of what
  changed, what it touches and what looks risky, so the reviewer starts
  from a summary instead of from scratch.
- A second trusted reviewer can approve contributions, while only the lead
  developer can make things go live.
- Two clearly labeled actions, "update staging" and "update the live site",
  with going live waiting on one click of approval. This removes the
  hand-switched line.
- A fixed release day, so whatever passed on staging goes live weekly and
  nobody has to ask.
These can be combined. If you can help build any of them, write to
Info@Needpedia.org

WHERE TO LOOK IN THE CODE
config/deploy.rb
config/deploy/production.rb
config/deploy/staging.rb
.github/workflows/deploy.yml
Capfile
Dockerfile and docker-compose.yml (for running a private copy only)
Volunteer Dev Flow Chart.png

Code: https://github.com/Queuevius/Needpedia