1.job
https://www.linkedin.com/jobs/view/4458955020/?trk=eml-email_job_alert_digest_01-primary_job_list-0-jobcard_body_0_jobid_4458955020_ssid_15877655180_fmid_8zn75c~mtfk7fly~fw&refId=kZwLCpvRMrOYXEyPH4JS5A%3D%3D&trackingId=4JFMt15iAS%2BrU30dNMU6AA%3D%3D

この求人について
Linux / Windows サーバー以下のいずれかのOSについて実務経験を有すること。• Linux（SLES / RHEL系）• Windows Serverただし、単純な運用オペレーションではなく、以下の業務を自力で実施できるレベルを想定。必須スキル• OSログの確認・解析• サービス起動・停止管理• プロセス確認• ネットワーク疎通確認• SSL証明書確認• DNS名前解決確認• サービス障害の一次切り分け例:• systemctl• journalctl• netstat / ss• nslookup• dig• ping• traceroute• opensslなどを利用し、自力で原因候補を絞り込めること。________________________________________LDAP / Directory Service以下のいずれかの経験。• Active Directory• eDirectory• OpenLDAP• Oracle Directory• Red Hat Directory Server等のディレクトリ製品。必須スキル以下を理解していること。• LDAPの基本構造• DN• RDN• OU• Object Class• Attribute• Search Filter例:uid=tanaka,ou=users,o=companyを見て、• ユーザーオブジェクト• 所属OU• LDAPツリー構造が理解できること。また、(&(objectClass=Person)(uid=test))程度のLDAPフィルタを読めること。________________________________________認証・認可以下のいずれかの実務経験または知識。• SAML• OAuth2• OpenID Connect• Kerberos• LDAP認証求めるレベル認証失敗時に、• IdP• SP• AD• LDAPのどこで失敗している可能性があるかを切り分けられること。プロトコル設計レベルではなく、製品サポートに必要なトラブルシュートレベルを想定。________________________________________ネットワーク以下の基本知識を有すること。• TCP/IP• DNS• HTTP• HTTPS• Load Balancer• Proxy求めるレベル通信障害発生時に、• DNS解決• ポート到達性• SSLハンドシェイク• HTTPレスポンスを確認し、問題箇所のあたりを付けられること。

11/26	OpenText 产品体系、公司业务
11/27	IAM、SSO、SAML、OAuth、OIDC
11/28	LDAP、Active Directory、认证故障排查
11/29	Linux、Windows、网络、日志分析
11/30	英语技术沟通、客户支持流程

第一个月：熟悉产品和团队
理解产品架构、内部支持流程、Escalation 流程，熟悉知识库和常见客户问题。

第2～3个月：建立技术影响力
独立处理复杂 Case，积累 RCA 案例，建立与全球 Engineering 团队的合作关系。

第6～12个月：争取职业升级
从 Senior Support Specialist 逐步向 TAM、Technical Consultant 或 Solution Architect 发展。

OpenText Product Documentation Portal
https://docs.microfocus.com/?utm_source=chatgpt.com

Customer support
https://www.opentext.com/support?utm_source=chatgpt.com

准备英文自我介绍（1分钟）
准备日文自我介绍（1分钟）

Hi everyone,
It's a pleasure to meet you all. My name is Guangyuan, and I'm excited to join OpenText as a Senior Technical Support Specialist.
I have extensive experience in enterprise technical support, cybersecurity, networking, and cloud technologies.
Throughout my career, I've worked with several global technology companies, including VMware, Tableau, Cybereason, MuleSoft, and Zscaler.
My technical background covers Linux, TCP/IP networking, security, cloud platforms, API integrations, and enterprise troubleshooting.
In my previous roles, I worked closely with enterprise customers to investigate complex technical issues, identify root causes, and collaborate with engineering teams to deliver effective solutions.
I really enjoy solving challenging technical problems and helping customers achieve their business goals.
I'm looking forward to learning more about OpenText's products, sharing my experience with the team, and contributing to our success.
Thank you, and I'm very happy to be here!

皆さん、初めまして。于（ユウ）と申します。
この度、Senior Technical Support SpecialistとしてOpenTextに入社いたしました。
これまでIT業界で長年、テクニカルサポート、サイバーセキュリティ、ネットワーク、クラウド関連の業務に携わってまいりました。
これまでVMware、Tableau、Cybereason、MuleSoft、Zscalerなど、グローバル企業での勤務経験があります。
特に、Linux、TCP/IP、ネットワークセキュリティ、API連携、エンタープライズ環境におけるトラブルシューティングを得意としております。
これまでの経験を活かしながら、OpenTextの製品や技術について積極的に学び、チームやお客様に貢献していきたいと考えております。
まだまだ勉強することも多いと思いますが、皆さんと一緒に仕事ができることを楽しみにしております。
これからどうぞよろしくお願いいたします。



onboarding:
1.SuccessFactors - Opentext
https://aq0xj1ewv.accounts.ondemand.com/saml2/idp/sso?sp=https://www.successfactors.com/Opentext&idp=https://aq0xj1ewv.accounts.ondemand.com



LDAP
1.DIT directory information treee
2.DN distinguished name LDAPディレクトリ内のオブジェクトの場所を一意に識別するための名前です(例：cn=Tanaka,ou=Users,dc=company,dc=com)
3.CN（Common Name）LDAPオブジェクトの名前を表す属性です。例：cn=Tanaka
4.OU（Organizational Unit）、ディレクトリ内のユーザーやグループなどを組織的に分類するために使用します。
例：
　　dc=company,dc=com
    ├── ou=Tokyo
    ├── ou=Osaka
    └── ou=Engineering

5.DC = Domain Component LDAPディレクトリの階層構造において、ドメイン名を構成する要素を表す属性です。
例：dc=company,dc=com








