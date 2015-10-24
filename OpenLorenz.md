## Project Repository ##

- [Original Project Repsository](https://github.com/hpc/OpenLorenz)
- [UIUC Project Fork](https://github.com/LLNL-Collaboration/OpenLorenz)

## Motivation ##

As an initial step for understanding the basic web infrastructure that powers Lorenz and complete a simple data visualization pipeline, we'll use deploying OpenLorenz as an initial task that can be done in parallel with Conduit work and security considerations. I (Thomas Anthony Mendoza) will help guide the team members working on this task through this process when help is necessary.

## Summary of Main Tasks ##

- Set up an apache web server either on a laptop or other dedicated server space
  - Secure client-server communication with TLS
  - Implement some authentication mechanism (Basic auth with a static password file to start)
- Configure OpenLorenz
  - The README file on github has most of the information necessary about this operation
- Write a simple endpoint and portlet to render data
  - Eventually this endpoint will be fed by Conduit
  - Can contain mock JSON data until a direct path to Conduit can be established

## Further Considerations ##

- What are the security weaknesses inherent with this setup?
- How can we generalize some of this process?
- How does this setup compare to what actually exists in LC (use of suexec, authentication scheme, etc)? This will be discussed further as access becomes available.