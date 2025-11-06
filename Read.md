healthcare-automation/
│
├── .gitignore
├── package.json
├── playwright.config.ts
├── tsconfig.json
│
├── data/
│   ├── credentials.json
│   └── testData.json
│
├── pages/
│   ├── BasePage.ts
│   ├── Appointment.page.ts
│   ├── Dashboard.page.ts
│   ├── Login.page.ts
│   └── Patient.page.ts
│
├── reports/
│   ├── allure-report/
│   ├── allure-results/
│   └── html/
│
├── tests/
│   ├── apitest/
│   │      ├── appointmentApi.spec.ts
│   │      ├── loginApi.spec.ts
│   │      └── patientApi.spec.ts
│   │
│   └── uitest/
│          ├── appointment.spec.ts
│          ├── login.spec.ts
│          └── patientRegistration.spec.ts
│
└── utils/
    ├── constants.ts
    ├── enum.ts
    ├── features.ts
    └── library.ts    .
