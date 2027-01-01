
@Library('jenkins-shared-library@main') _

deployApp(
    appName: 'sport-shop',
    imageName: 'bidin19/sport-shop',
    domain: 'sport-shop.bidin.cfd',
    containerPort: 9999,

    gitUrl: 'https://github.com/Tollahhamadabidin/sport-shop-reactjs.git',
    branch: 'main',

    dockerfile: 'prod.Dockerfile',
    credentialsId: 'dockerhub-credentials',

    buildAgent: 'built-in',
    deployAgent: 'worker',

    network: 'traefik-public',
    certResolver: 'letsencrypt'
)
