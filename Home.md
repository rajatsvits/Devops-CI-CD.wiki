Welcome to the DevOps-CI-CD wiki!

1. Developers' job is to continuously create things/features.
2. Operation team wants to keep things running with new features.
So with CI/CD, both teams have to works together. This is generally called DevOps.

IaC:  Infrastructure as Code: environments like production

3. Blue-green deployment:
-> Two environments where the latest version is deployed to offline environments -> test the Environment -> allow access to users -> if not working change it back to other environments with the old version.

4. Canary release: 
-> Small percentage of users to use the new feature.

5. Feature flag :
-> allow deploying code to Environment without release to the user.

Provides flexibility and control. But it's an overhead

6. Try running test in parallel because running test consumer times.