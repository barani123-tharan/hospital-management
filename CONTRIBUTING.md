# Team workflow · Thanglish

## 1. First time setup

Team lead-kitta task confirm pannunga. Example-ku FE 2 booking page work panraanga.

**Write access irundha** terminal-la indha commands run pannunga.

```bash
git clone https://github.com/barani123-tharan/hospital-management.git
cd hospital-management
git switch develop
git pull --ff-only origin develop
git switch feature/appointments
git merge develop
```

Branch already create panniyachu. Unga assigned branch name use pannunga. Pudhu task-ku mattum develop-la irundhu `git switch -c feature/new-task` use pannunga.

**Write access illaina** GitHub-la Fork click pannunga. Unga fork URL-a copy panni clone pannunga. Repo folder-kulla indha commands run pannunga.

```bash
git remote add upstream https://github.com/barani123-tharan/hospital-management.git
git fetch upstream
git switch -c my-booking-work upstream/develop
```

## 2. Code upload

Booking page ready aana changes check pannunga. Assigned files mattum stage pannunga.

```bash
git status
git add frontend/src/pages/appointments/
git diff --cached
git commit -m "Show available slots and handle a booking conflict"
git push -u origin HEAD
```

Add files-a select pannum. Commit local-la save pannum. Push GitHub-ku upload pannum.

## 3. Pull request

GitHub > Pull requests > New pull request. Base repo **barani123-tharan/hospital-management**, base branch **develop**. Compare-la unga work branch select pannunga. Fork-na compare across forks use pannunga.

Example title — Handle booking conflicts without losing the selected doctor.
Test steps, screenshot with dummy data and pending work add pannunga. Reviewer feedback vandha same branch-la fix, commit, push pannunga. PR update aagum.

## 4. Integration

Lead approve panni merge pannadhukku apram other developers latest changes sync pannanum. Current feature branch-la clean working tree irukkumbodhu `git fetch origin` then `git merge origin/develop`. Fork use pannina origin-ku badhila upstream use pannunga. Conflict vandha file owner kooda resolve panni retest pannunga. Force push avoid pannunga.

## 5. Testing and release

QA issue create pannuvaanga. Developer develop-la irundhu fix branch create panni PR anuppuvaar. QA retest pass aana issue close pannunga. Release-ku lead develop to main PR open pannuvaar.

## Team practice

- Rendu patients same slot select pannina second patient-ku enna kaattanum?
- Feature branch push pannadhum main-la change varuma?
- React-ku database password yen thevai illa?
