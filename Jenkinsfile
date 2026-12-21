// Branch discovery is configured in Jenkins; skip contribution branches before allocating an agent.
if (!github.isPullRequest() && !(env.BRANCH_NAME ==~ /(?:master|main|v[0-9]+(?:\.(?:[0-9]+|x)){1,2})/)) {
    echo "Skipping branch ${env.BRANCH_NAME}: only pull requests, master/main and version branches are built."
    currentBuild.result = 'NOT_BUILT'
    return
}

pipeline {
    agent {
        kubernetes {
            inheritFrom 'ubuntu-2404'
            yaml """
spec:
  containers:
  - name: jnlp
    resources:
      requests:
        memory: "6Gi"
      limits:
        memory: "6Gi"
"""
        }
    }

    tools {
        maven 'apache-maven-latest'
        jdk 'openjdk-jdk21-latest'
    }

    environment {
        BUILD_KEY = (github.isPullRequest() ? CHANGE_TARGET : BRANCH_NAME).replaceFirst(/^v/, '')
        CAPELLA_PRODUCT_PATH = "${WORKSPACE}/capella/capella"
        CAPELLA_BRANCH = '2026.12.0'
        JACOCO_VERSION = '0.8.15'
      }

      options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }
    
    stages {
    
        stage('Generate Target Platform') {
            steps {        
                script { 
                    if(github.isPullRequest()){
                        github.buildStartedComment()
                    }
        
                    currentBuild.description = BUILD_KEY
                    
                    sh 'env'
                    sh 'mvn clean verify -f releng/org.polarsys.capella.diffmerge.defer.releng.target/pom.xml'
                   }
             }
        }
        
        stage('Build and Package') {
              steps {
                  script {
                      def customParams = github.isPullRequest() ? '-DSKIP_SONAR=true' : '-Psign'
              
                      sh "mvn -Djacoco.skip=true -DjavaDocPhase=none ${customParams} clean package -f pom.xml"
                   }
             }
        }

        stage('Deploy to Nightly') {
              steps {
                script {
                    def deploymentDirName = 
                        (github.isPullRequest() ? "${BUILD_KEY}-${BRANCH_NAME}-${BUILD_ID}" : "${BRANCH_NAME}-${BUILD_ID}")
                        .replaceAll('/','-')        
                    
                    deployer.addonNightlyDropins("${WORKSPACE}/releng/org.polarsys.capella.diffmerge.defer.releng.site/target/*-dropins-*.zip", deploymentDirName)
                    deployer.addonNightlyUpdateSite("${WORKSPACE}/releng/org.polarsys.capella.diffmerge.defer.releng.site/target/*-updateSite-*.zip", deploymentDirName)                    
					currentBuild.description = "${deploymentDirName} - <a href=\"https://download.eclipse.org/capella/addons/deferredmerge/dropins/nightly/${deploymentDirName}\">drop-in</a> - <a href=\"https://download.eclipse.org/capella/addons/deferredmerge/updates/nightly/${deploymentDirName}\">update-site</a>"
                   }
             }
        }
        
        stage('Download Capella') {
            steps {
                script {
                    def capellaURL = capella.getDownloadURL("${CAPELLA_BRANCH}", 'linux', '')
                    
                    sh "curl -k -o capella.tar.gz ${capellaURL}"
                    sh "tar xzf capella.tar.gz"

                   }
             }
        }

        stage('Install test features') {
            steps {
                script {
                    sh "chmod 755 ${CAPELLA_PRODUCT_PATH}"
                    sh "chmod 755 ${WORKSPACE}/capella/jre/bin/java"
                    
					eclipse.installFeature("${CAPELLA_PRODUCT_PATH}", "${capella.getTestUpdateSiteURL(CAPELLA_BRANCH)},${capella.getRCPUpdateSiteURL(CAPELLA_BRANCH)}", 'org.polarsys.capella.test.feature.feature.group')
                    
                    eclipse.installFeature("${CAPELLA_PRODUCT_PATH}", "file:/${WORKSPACE}/releng/org.polarsys.capella.diffmerge.defer.releng.site/target/repository/".replace("\\", "/"), 'org.polarsys.capella.diffmerge.defer.feature.feature.group')
                    eclipse.installFeature("${CAPELLA_PRODUCT_PATH}", "file:/${WORKSPACE}/releng/org.polarsys.capella.diffmerge.defer.releng.site/target/repository/".replace("\\", "/"), 'org.polarsys.capella.diffmerge.defer.tests.feature.feature.group')
                   }
             }
        }

        stage('Run tests') {
            steps {
                script {
                    wrap([$class: 'Xvnc', takeScreenshot: false, useXauthority: true]) {
                        sh "curl -fL -o jacoco.zip https://repo.maven.apache.org/maven2/org/jacoco/jacoco/${JACOCO_VERSION}/jacoco-${JACOCO_VERSION}.zip"
                        sh 'unzip -oq jacoco.zip -d jacoco'
                        tester.runUITests("${CAPELLA_PRODUCT_PATH}", 'DiffMergeDeferTestSuite', 'org.polarsys.capella.diffmerge.defer.tests.ju', 
                            ['org.polarsys.capella.diffmerge.defer.tests.ju.testsuites.DiffMergeDeferTestSuite'])                             
                    }
                }
            }
        }

        stage('Run RCPTT') {
            steps {
                script {
                    wrap([$class: 'Xvnc', takeScreenshot: false, useXauthority: true]) {
                        def jacocoPrepareAgent = "-Djacoco.destFile=${WORKSPACE}/jacoco.exec -Djacoco.append=true org.jacoco:jacoco-maven-plugin:${JACOCO_VERSION}:prepare-agent"
                        sh "mvn -e ${jacocoPrepareAgent} verify -Prcptt"
                    }
                }
            }
        }

        stage('Sonar') {
            steps {
                script {
                    sh "mvn -Djacoco.dataFile=${WORKSPACE}/jacoco.exec org.jacoco:jacoco-maven-plugin:${JACOCO_VERSION}:report"
                    sonar.runSonar("eclipse-capella_capella-deferred-merge", "eclipse-capella/capella-deferred-merge", 'sonarcloud-token-capella-deferred-merge')
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts allowEmptyArchive: true, artifacts: '**/*.log, *.log, *.exec, DiffMergeDeferTestSuite.xml, **/target/surefire-reports/**, **/target/results/**'
            script {
                def uiResults = junit allowEmptyResults: false, testResults: 'DiffMergeDeferTestSuite.xml'
                def rcpttResults = junit allowEmptyResults: false, testResults: 'tests/org.polarsys.capella.diffmerge.defer.tests.rcptt/target/surefire-reports/*.xml'
                if (uiResults.failCount > 0 || rcpttResults.failCount > 0) {
                    currentBuild.result = 'FAILURE'
                }
            }
        }
        
    	success  {
    		script {
    			if(github.isPullRequest()){
        			github.buildSuccessfullComment()
        		}
        	}
    	}
    	
	    unstable {
	    	script {
	    		if(github.isPullRequest()){
	        		github.buildUnstableComment()
	        	}
	        }
	    }
    
	    failure {
	    	script {
	    		if(github.isPullRequest()){
	        		github.buildFailedComment()
	        	}
	        }
	    }
	    
	    aborted {
	    	script {
	    		if(github.isPullRequest()){
	        		github.buildAbortedComment()
	        	}
	        }
	    }
      }

}