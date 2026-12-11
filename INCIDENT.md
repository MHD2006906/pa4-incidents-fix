
# PA4 Pipeline Incidents

## Fault 1: Uptime Calculation
Symptom: The test showed 200% instead of 50%.
Cause: The numbers were in the wrong order.
Fix: Switched the numbers in linkwatch.py.
Prevent: Test calculations before using them.

## Fault 2: Wrong Status Code

Symptom: The server returned 200 instead of 404.
Cause: The wrong status code was used.
Fix: Changed 200 to 404 in server.py.
Prevent: Test different URLs.

## Fault 3: Wrong Docker File Name

Symptom: Docker tried to run app.py.
Cause: The file name was wrong.
Fix: Changed app.py to server.py in Dockerfile.
Prevent: Check file names before running Docker.

## Fault 4: Jenkins Test Problem

Symptom: Jenkins showed success even if tests failed.
Cause: The command used || true.
Fix: Removed || true from Jenkinsfile.
Prevent: Make sure Jenkins shows test failures.

## Fault 5: GitHub Actions Problem

Symptom: GitHub Actions used the wrong job name.
Cause: It used tests instead of test.
Fix: Changed tests to test in ci.yml.
Prevent: Check job names.

## Fault 6: Wrong Image Name

Symptom: Docker Compose used seed-30.
Cause: The seed number was wrong.
Fix: Changed seed-30 to seed-23 in compose.yaml.
Prevent: Check image names.

## Fault 7: Ansible Variable Problem

Symptom: Ansible could not find app_folder.
Cause: The variable name was wrong.
Fix: Changed app_folder to app_dir in ansible/site.yml.
Prevent: Check variable names.

## Fault 8: Docker Ports Problem

Symptom: The ports format was wrong.
Cause: The port was not written as a list.
Fix: Added a dash before the port in compose.yaml.
Prevent: Check the Compose file format.
