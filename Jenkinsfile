pipeline {
  agent { label 'electronix'}

  stages {
    stage ('Hello') { steps { echo "Hello Jenkins Friends"} }
    stage ('Hello-Second') { steps { echo "Hello Jenkins Second" } }
  
  }  
post {
  success {
    echo "Pipeline Pass"
    mail to: "Hariomharish50@gmail.com",
    subject: "SUCCESS",
    body: "EMAIL WORKING"  
  }
  failure {
    echo "Pipeline Fail"
  }
}
} 



