### Reading GIT_TAG variable
To read the Git tag in Jenkins using the Git plugin, you can use the `GIT_BRANCH` environment variable. The `GIT_BRANCH` variable contains the Git branch or tag that triggered the build.

In your Jenkins job configuration, you can access the Git tag as follows:

1. Go to your Jenkins job configuration.
2. Under the "Build Environment" section, check the "Provide environment variables to the build" option.
3. Add a new "Git" option and set the "Name" to something like `GIT_TAG`.
4. In the "Refspec" field, enter `+refs/tags/*:refs/remotes/origin/tags/*` to fetch tags from the remote repository.
5. Save your job configuration.

Now, you can access the Git tag within your Jenkins job using the `GIT_TAG` environment variable.

For example, you can use the following script in a Jenkins build step to print the Git tag:

```groovy
println "Git tag: ${env.GIT_TAG}"
```

This will output the Git tag that triggered the build. You can use the `env.GIT_TAG` variable in your Jenkins pipeline or other build steps to access the Git tag value.


### Jenkins Remote job trigger java code
Example of Java code that triggers a remote build in Jenkins with a Git tag as a build parameter:

```java
import java.io.IOException;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class JenkinsRemoteBuildTrigger {
    public static void main(String[] args) {
        String jenkinsUrl = "http://your_jenkins_url";
        String jobName = "your_job_name";
        String gitTag = "your_git_tag";
        String username = "your_username";
        String apiToken = "your_api_token";

        String auth = Base64.getEncoder().encodeToString((username + ":" + apiToken).getBytes(StandardCharsets.UTF_8));

        try {
            String urlStr = jenkinsUrl + "/job/" + jobName + "/buildWithParameters?GIT_TAG=" + gitTag;
            URL url = new URL(urlStr);
            HttpURLConnection conn = (HttpURLConnection) url.openConnection();
            conn.setRequestMethod("POST");
            conn.setRequestProperty("Authorization", "Basic " + auth);

            int responseCode = conn.getResponseCode();
            if (responseCode == HttpURLConnection.HTTP_CREATED) {
                System.out.println("Remote build triggered successfully.");
            } else {
                System.out.println("Failed to trigger remote build. Response code: " + responseCode);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

Make sure to replace the following placeholders with your actual information:

- `your_jenkins_url`: The URL of your Jenkins server.
- `your_job_name`: The name of the Jenkins job you want to trigger.
- `your_git_tag`: The Git tag you want to pass as a build parameter.
- `your_username`: Your Jenkins username.
- `your_api_token`: Your Jenkins API token.

You can run this Java code to trigger the remote build in Jenkins with the specified Git tag as a build parameter.


### Jenkins - Git Tag from Jira API
To obtain a Git tag from the Jira API for the next coming release deployment request in the example provided, you can make an HTTP request to the Jira API and parse the response to extract the relevant information. Here's an updated example using the Jenkins Pipeline:

```groovy
pipeline {
    agent any

    stages {
        stage('Retrieve Git Tag') {
            steps {
                script {
                    def jiraUrl = 'https://your_jira_url'  // Replace with your Jira URL
                    def jiraApiUrl = "${jiraUrl}/rest/api/2/search"
                    def jiraUsername = 'your_jira_username'
                    def jiraApiToken = 'your_jira_api_token'
                    def jiraProjectKey = 'your_jira_project_key'
                    def jiraReleaseStatus = 'your_jira_release_status'
                    
                    // Make HTTP request to Jira API
                    def response = httpRequest(
                        authentication: "${jiraUsername}:${jiraApiToken}",
                        url: jiraApiUrl,
                        contentType: 'application/json',
                        httpMode: 'POST',
                        requestBody: """
                        {
                            "jql": "project = ${jiraProjectKey} AND status = '${jiraReleaseStatus}' ORDER BY created DESC",
                            "maxResults": 1,
                            "fields": ["fixVersions"]
                        }
                        """
                    )
                    
                    // Parse Jira API response to extract Git tag
                    def jsonSlurper = new groovy.json.JsonSlurper()
                    def json = jsonSlurper.parseText(response.content)
                    def fixVersions = json.issues[0].fields.fixVersions
                    def gitTag = fixVersions[0].name
                    
                    echo "Git tag: ${gitTag}"
                    
                    checkout([$class: 'GitSCM', branches: [[name: gitTag]], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: 'https://your_git_repository_url.git']]])
                }
            }
        }
        
        // Additional stages and steps can be added as needed
    }
}
```

In this example, we assume that you want to retrieve the Git tag from the latest issue with a specific Jira release status. Update the following placeholders with your actual information:

- `'https://your_jira_url'`: The URL of your Jira instance.
- `'your_jira_username'`: Your Jira username.
- `'your_jira_api_token'`: Your Jira API token or password.
- `'your_jira_project_key'`: The key of your Jira project.
- `'your_jira_release_status'`: The specific release status you want to target (e.g., "Deployment Pending").

The script uses the Jira API's `search` endpoint to find the latest issue matching the specified project and release status. It retrieves the `fixVersions` field from the issue, assuming the Git tag information is stored there. The first `fixVersions` entry is extracted as the Git tag value.

Finally, the `checkout` step is used to check out the code corresponding to the retrieved Git tag.

Please adjust the script according to your Jira configuration and the specific field where the Git tag information is stored.


### Git tag from external API.
To use the Git tag obtained from the API code for checking out the corresponding codebase in Jenkins, you can leverage the Jenkins Pipeline's `checkout` step with the `ref` parameter set to the retrieved Git tag value. Here's an example:

```groovy
pipeline {
    agent any

    stages {
        stage('Retrieve Git Tag') {
            steps {
                script {
                    def apiUrl = 'https://your_external_api.com/git/tag'  // Replace with your API URL
                    def response = httpRequest(url: apiUrl, httpMode: 'GET')
                    def gitTag = response.content.trim()

                    echo "Git tag: ${gitTag}"
                    
                    checkout([$class: 'GitSCM', branches: [[name: gitTag]], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: 'https://your_git_repository_url.git']]])
                }
            }
        }
        
        // Additional stages and steps can be added as needed
    }
}
```

In the code above, after retrieving the Git tag from the API response, the `checkout` step is used with the `ref` parameter set to the `gitTag` value. This will instruct Jenkins to checkout the code corresponding to the retrieved Git tag. 

Make sure to replace `'https://your_external_api.com/git/tag'` with the actual URL of your external API endpoint that provides the Git tag. Additionally, update `'https://your_git_repository_url.git'` with the URL of your Git repository where the codebase is located.

By including the `checkout` step with the appropriate Git tag value, you can dynamically checkout the corresponding codebase in Jenkins based on the retrieved Git tag from the API.


### Jenkins - GIT Jira multiple pipelines
For multiple pipelines, you can wrap the existing code within a loop and provide the necessary configuration details for each pipeline. Here's an updated example that demonstrates how to handle multiple pipelines in the Jenkins Pipeline:

```groovy
def pipelines = [
    [
        jiraProjectKey: 'project1',
        jiraReleaseStatus: 'Deployment Pending',
        gitRepositoryUrl: 'https://git_repo_1.git'
    ],
    [
        jiraProjectKey: 'project2',
        jiraReleaseStatus: 'Ready for Deployment',
        gitRepositoryUrl: 'https://git_repo_2.git'
    ]
]

pipeline {
    agent any

    stages {
        stage('Retrieve Git Tag and Checkout') {
            steps {
                script {
                    for (def pipeline in pipelines) {
                        def jiraUrl = 'https://your_jira_url'  // Replace with your Jira URL
                        def jiraApiUrl = "${jiraUrl}/rest/api/2/search"
                        def jiraUsername = 'your_jira_username'
                        def jiraApiToken = 'your_jira_api_token'
                        
                        def jiraProjectKey = pipeline.jiraProjectKey
                        def jiraReleaseStatus = pipeline.jiraReleaseStatus
                        def gitRepositoryUrl = pipeline.gitRepositoryUrl
                        
                        // Make HTTP request to Jira API
                        def response = httpRequest(
                            authentication: "${jiraUsername}:${jiraApiToken}",
                            url: jiraApiUrl,
                            contentType: 'application/json',
                            httpMode: 'POST',
                            requestBody: """
                            {
                                "jql": "project = ${jiraProjectKey} AND status = '${jiraReleaseStatus}' ORDER BY created DESC",
                                "maxResults": 1,
                                "fields": ["fixVersions"]
                            }
                            """
                        )
                        
                        // Parse Jira API response to extract Git tag
                        def jsonSlurper = new groovy.json.JsonSlurper()
                        def json = jsonSlurper.parseText(response.content)
                        def fixVersions = json.issues[0].fields.fixVersions
                        def gitTag = fixVersions[0].name
                        
                        echo "Pipeline: ${jiraProjectKey}"
                        echo "Git tag: ${gitTag}"
                        
                        checkout([$class: 'GitSCM', branches: [[name: gitTag]], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: gitRepositoryUrl]]])
                    }
                }
            }
        }
        
        // Additional stages and steps can be added as needed
    }
}
```

In this example, the `pipelines` variable is an array that contains multiple pipeline configurations. Each pipeline configuration includes the Jira project key, release status, and Git repository URL.

The script then iterates through each pipeline configuration using a `for` loop. Inside the loop, it retrieves the relevant details from the current pipeline configuration and performs the Jira API request to obtain the Git tag. The Git tag is then used to checkout the corresponding code from the specified Git repository URL.

By populating the `pipelines` array with the necessary pipeline configurations, you can define multiple pipelines and handle them within a single Jenkins Pipeline script.

Please ensure that you update the placeholders (`'https://your_jira_url'`, `'your_jira_username'`, `'your_jira_api_token'`, etc.) with your actual information and adjust the script according to your specific requirements for each pipeline.


### Nightly builds and on commit builds
To configure the script to run on commit with the commit hash and also nightly at 10 PM using the Jira API Git tag, along with fixed flags for build, test, scan, deploy, etc., you can modify the Jenkins Pipeline script accordingly. Here's an updated example:

```groovy
def pipelines = [
    [
        jiraProjectKey: 'project1',
        jiraReleaseStatus: 'Deployment Pending',
        gitRepositoryUrl: 'https://git_repo_1.git'
    ],
    [
        jiraProjectKey: 'project2',
        jiraReleaseStatus: 'Ready for Deployment',
        gitRepositoryUrl: 'https://git_repo_2.git'
    ]
]

pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')  // Run on every commit (every 5 minutes)
        cron('0 22 * * *')     // Run nightly at 10 PM
    }

    stages {
        stage('Retrieve Git Tag and Checkout') {
            steps {
                script {
                    for (def pipeline in pipelines) {
                        def jiraUrl = 'https://your_jira_url'  // Replace with your Jira URL
                        def jiraApiUrl = "${jiraUrl}/rest/api/2/search"
                        def jiraUsername = 'your_jira_username'
                        def jiraApiToken = 'your_jira_api_token'
                        
                        def jiraProjectKey = pipeline.jiraProjectKey
                        def jiraReleaseStatus = pipeline.jiraReleaseStatus
                        def gitRepositoryUrl = pipeline.gitRepositoryUrl
                        
                        // Make HTTP request to Jira API
                        def response = httpRequest(
                            authentication: "${jiraUsername}:${jiraApiToken}",
                            url: jiraApiUrl,
                            contentType: 'application/json',
                            httpMode: 'POST',
                            requestBody: """
                            {
                                "jql": "project = ${jiraProjectKey} AND status = '${jiraReleaseStatus}' ORDER BY created DESC",
                                "maxResults": 1,
                                "fields": ["fixVersions"]
                            }
                            """
                        )
                        
                        // Parse Jira API response to extract Git tag
                        def jsonSlurper = new groovy.json.JsonSlurper()
                        def json = jsonSlurper.parseText(response.content)
                        def fixVersions = json.issues[0].fields.fixVersions
                        def gitTag = fixVersions[0].name
                        
                        echo "Pipeline: ${jiraProjectKey}"
                        echo "Git tag: ${gitTag}"
                        
                        checkout([$class: 'GitSCM', branches: [[name: gitTag]], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: gitRepositoryUrl]]])
                    }
                }
            }
        }
        
        stage('Build') {
            steps {
                // Add build steps here
            }
        }
        
        stage('Test') {
            steps {
                // Add test steps here
            }
        }
        
        stage('Scan') {
            steps {
                // Add scan steps here
            }
        }
        
        stage('Deploy') {
            steps {
                // Add deploy steps here
            }
        }
        
        // Additional stages and steps can be added as needed
    }
}
```

In this example, the Jenkins Pipeline is configured with two triggers:

1. `pollSCM('H/5 * * * *')`: This trigger runs the pipeline on every commit by polling the SCM (source code management) system. It is set to run every 5 minutes (`H/5`) to check for new commits.

2. `cron('0 22 * * *')`: Runs nightly at 10pm.


### Read commit messages for build configuration
To read commit messages to determine the flags for various stages in the example provided, you can modify the Jenkins Pipeline script to extract and parse the commit messages. Here's an updated example that demonstrates how to achieve this:

```groovy
def pipelines = [
    [
        jiraProjectKey: 'project1',
        jiraReleaseStatus: 'Deployment Pending',
        gitRepositoryUrl: 'https://git_repo_1.git'
    ],
    [
        jiraProjectKey: 'project2',
        jiraReleaseStatus: 'Ready for Deployment',
        gitRepositoryUrl: 'https://git_repo_2.git'
    ]
]

pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')  // Run on every commit (every 5 minutes)
        cron('0 22 * * *')     // Run nightly at 10 PM
    }

    stages {
        stage('Retrieve Git Tag and Checkout') {
            steps {
                script {
                    for (def pipeline in pipelines) {
                        def jiraUrl = 'https://your_jira_url'  // Replace with your Jira URL
                        def jiraApiUrl = "${jiraUrl}/rest/api/2/search"
                        def jiraUsername = 'your_jira_username'
                        def jiraApiToken = 'your_jira_api_token'
                        
                        def jiraProjectKey = pipeline.jiraProjectKey
                        def jiraReleaseStatus = pipeline.jiraReleaseStatus
                        def gitRepositoryUrl = pipeline.gitRepositoryUrl
                        
                        // Make HTTP request to Jira API
                        def response = httpRequest(
                            authentication: "${jiraUsername}:${jiraApiToken}",
                            url: jiraApiUrl,
                            contentType: 'application/json',
                            httpMode: 'POST',
                            requestBody: """
                            {
                                "jql": "project = ${jiraProjectKey} AND status = '${jiraReleaseStatus}' ORDER BY created DESC",
                                "maxResults": 1,
                                "fields": ["fixVersions"]
                            }
                            """
                        )
                        
                        // Parse Jira API response to extract Git tag
                        def jsonSlurper = new groovy.json.JsonSlurper()
                        def json = jsonSlurper.parseText(response.content)
                        def fixVersions = json.issues[0].fields.fixVersions
                        def gitTag = fixVersions[0].name
                        
                        echo "Pipeline: ${jiraProjectKey}"
                        echo "Git tag: ${gitTag}"
                        
                        checkout([$class: 'GitSCM', branches: [[name: gitTag]], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: gitRepositoryUrl]]])
                    }
                }
            }
        }
        
        stage('Build') {
            steps {
                script {
                    def commitMessage = sh(returnStdout: true, script: 'git log --format=%B -n 1')
                    
                    if (commitMessage.contains("[build]")) {
                        // Run build steps
                        echo "Running build steps..."
                    } else {
                        echo "Skipping build..."
                    }
                }
            }
        }
        
        stage('Test') {
            steps {
                script {
                    def commitMessage = sh(returnStdout: true, script: 'git log --format=%B -n 1')
                    
                    if (commitMessage.contains("[test]")) {
                        // Run test steps
                        echo "Running test steps..."
                    } else {
                        echo "Skipping test..."
                    }
                }
            }
        }
        
        stage('Scan') {
            steps {
                script {
                    def commitMessage = sh(returnStdout: true, script: 'git log --format=%B