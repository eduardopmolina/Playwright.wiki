# Shift Left Strategy (Early Testing)
Shift Left focuses on integrating testing early in the software development lifecycle (SDLC) to catch defects sooner and reduce costs. 
# CICD
<img width="1696" height="1061" alt="image" src="https://github.com/user-attachments/assets/0c6fff20-3866-41e8-8152-cb67711893f0" />


# Key Benefits of Shift Left and Shift Right
Shift Left: **Reduces defects, lowers costs, and accelerates delivery by catching issues early.**
Shift Right: **Improves user experience, ensures system resilience, and provides real-world feedback for continuous improvement.**
By combining both strategies, organizations can achieve a holistic approach to quality assurance, ensuring software is both well-tested during development and continuously monitored and improved in production.
<img width="1878" height="921" alt="image" src="https://github.com/user-attachments/assets/2ef5a5aa-8a8a-4633-934c-507fee5c9209" />


Some good references -
[[text](https://www.datadoghq.com/blog/shift-left-testing-best-practices/)](https://www.datadoghq.com/blog/shift-left-testing-best-practices/)

https://snyk.io/articles/shift-left-testing/
https://testautomationu.applitools.com/
https://cloudbuilder.in/blogs/2021/04/02/shift-left-testing-1/

# Collaborative Requirements Analysis  
Involve QA teams during requirement gathering to identify testable scenarios early.
Use techniques like Behavior-Driven Development (BDD) to create shared understanding.
Unit Testing and Test-Driven Development (TDD) 

Developers write unit tests before or alongside code to ensure functionality.
Automate unit tests to run with every build.
Continuous Integration (CI)  
Integrate automated testing into CI pipelines to catch issues early.
Run static code analysis and linting tools to identify potential defects.
Early Exploratory Testing  
Conduct exploratory testing as soon as features are developed to uncover edge cases.
Shift Left Security  

Incorporate security testing early, such as static application security testing (SAST) and code reviews.
Shift Right Strategy (Testing in Production)
Shift Right focuses on testing in production and post-release to gather real-world feedback and improve quality. Best practices include:

# Use AI to your advantage!
# Releases Test Validation and Feature Flags  

Roll out features to a small subset of users to monitor performance and stability.
Use feature flags to toggle features on/off without redeploying.

# Monitoring and Observability 
(Logs, Metrics, Traces for proper investitagtio, analytics and end to end visibility.)  
Implement robust monitoring tools (e.g., Prometheus, Grafana, DataDog, Azure Monitoring) to track application health.
Use logging and tracing (e.g., ELK Stack, OpenTelemetry) to diagnose issues.
A/B Testing  

Test different versions of features with real users to determine the best-performing option.
Chaos Engineering  

Simulate failures in production to test system resilience (e.g., using tools like Chaos Monkey).
User Feedback Loops  

Collect feedback from users through surveys, analytics, and support channels.
Use feedback to prioritize bug fixes and feature improvements.
Incident Management  

Establish a robust incident response process to quickly address production issues.
Combining Shift Left and Shift Right
Continuous Feedback Loop: Use insights from Shift Right testing to improve Shift Left practices (e.g., updating test cases based on production issues).
Automation Across the SDLC: Automate testing at every stage, from development to production.
Cross-Functional Teams: Foster collaboration between developers, testers, and operations to ensure a holistic approach.
By integrating both strategies, you can achieve a balance of early defect prevention and real-world validation, ensuring high-quality software delivery.

# RIA Specific
Requirement Analysis

Understand the core functionalities, user flows, and business requirements.
Identify key features such as user registration, transfer process, currency options, and customer support.

# Test Planning
Define scope, objectives, resources, schedule, and deliverables.
Determine the types of testing to be performed.

# Types of Testing

## Functional Testing
Verify all features work as expected:
User registration and login.
Send and receive money procedures.
Currency conversion and rates display.
Payment options and validation.
Notifications and alerts.
Language and locale options.

## Usability Testing
Assess user interface and user experience for intuitiveness and ease of navigation.

## Compatibility Testing
Test across multiple browsers (Chrome, Firefox, Edge, Safari).
Test on various devices (desktops, tablets, smartphones).

## Performance Testing
Test load handling with multiple users.
Check website response times.
Identify bottlenecks during high traffic.

## Security Testing
Verify secure data transmission (SSL/TLS).
Test for vulnerabilities such as SQL injection, XSS, CSRF.
Validate login and authentication security.

## Localization and Internationalization Testing
Ensure language translations are accurate.
Verify currency conversions and regional settings.

## Accessibility Testing
Ensure compliance with accessibility standards (WCAG).

## Regression Testing
Re-test after bug fixes or updates to ensure no new issues are introduced.

## Test Environment Setup
Set up test servers and data.
Prepare testing tools and automation scripts if applicable.

## Test Data Preparation
Create test accounts and transaction data.
Prepare edge cases and invalid data inputs.

## Execution of Tests
Perform manual and automated testing as applicable.
Log defects and track issue resolution.
Reporting and Feedback
Document test results.
Summarize defects and suggested improvements.
Conduct review meetings to discuss outcomes.
Final Validation and Sign-off

Ensure all critical issues are resolved.
Approve the website for production deployment.