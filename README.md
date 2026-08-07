
Workplace services indítása:
tri-proxy.cmd -t https://my-tririga-ibm-tas.apps.fmdevago.beewise.digital/tririga/p/web/workplaceServices --views triview-workplace-services  --dirs 'C:\Users\Tóth Zoltán\OneDrive - Bee Wise 
Kft\repos-beewise\TAS-UX-all\triview-workplace-services'


tri-pull.cmd -t https://my-tririga-ibm-tas.apps.fmdevago.beewise.digital/tririga -u global.admin -p Körtefa12345! -v triapp-request-list -y 1


tri-deploy.cmd -t https://my-tririga-ibm-tas.apps.fmdevago.beewise.digital/tririga -u global.admin -p p93Jdns5e5zGkUqj -v triview-workplace-services -y 1