node('built-in')
{
    stage('ContinuousDownload') 
    {
       git 'https://github.com/IntelliqDevops/maven.git'
    }
    stage('ContinuousBuild') 
    {
       sh 'mvn package'
    }
    stage('ContinuousDeployment')
    {
       deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '58acdc4f-cf12-4133-ae96-5b8d4d34afef', path: '', url: 'http://40.67.177.255:8080')], contextPath: 'testapp', war: '**/*.war'
    }
    stage('ContinousTesting') 
    {
       git 'https://github.com/IntelliqDevops/FunctionalTesting.git'
       sh 'java -jar /var/lib/jenkins/workspace/ScriptedPipeline1/testing.jar'
    }  
    stage('ContinousDelivery') 
    {
       deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '58acdc4f-cf12-4133-ae96-5b8d4d34afef', path: '', url: 'http://20.98.130.247:8080')], contextPath: 'prodapp', war: '**/*.war' 
    }
    
}
