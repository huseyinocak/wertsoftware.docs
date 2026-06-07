# Wertsoftware Entities ve Domain Model Dokümantasyonu

**Dosya önerisi:** `wertsoftware.docs/architecture/entities-domain-model.md`  
**Proje:** Wertsoftware  
**Backend çözümü:** `Wertsoftware.Backend.slnx`  
**Ana projeler:** `Wertsoftware.Api`, `Wertsoftware.Entities`, `Wertsoftware.Services`  
**Mimari karar:** Controlled Component Builder destekli kurumsal tanıtım/CMS altyapısı

---

## 1. Proje Tanımı

Wertsoftware; kurumsal yazılım, web uygulamaları, mobil uygulamalar, backend/API çözümleri, dashboard sistemleri, elektronik proje geliştirme ve IoT çözümleri geliştiren teknoloji odaklı bir yazılım/proje geliştirme markasıdır.

Projenin public frontend tarafında temel olarak şu sayfalar bulunacaktır:

- Anasayfa
- Hakkımızda
- Hizmetlerimiz
- Projelerimiz
- Referanslarımız
- Blog
- İletişim
- Sıkça Sorulan Sorular
- Teklif Al / Proje Başlat

Bu yapı klasik sabit bir tanıtım sitesi olarak değil; dashboard üzerinden yönetilebilen, component tabanlı, asset store destekli ve AI entegrasyonuna açık bir CMS/platform olarak tasarlanacaktır.

---

## 2. Ana Mimari Karar: Controlled Component Builder

Wertsoftware projesinde tam serbest page builder kullanılmayacaktır. Bunun yerine kontrollü component builder yaklaşımı uygulanacaktır.

### 2.1. Yapılacaklar

- Frontend componentleri sabit ve önceden geliştirilmiş olacaktır.
- Dashboard bu componentleri sayfalara ekleyebilecektir.
- Dashboard component sırasını belirleyebilecektir.
- Dashboard component ayarlarını değiştirebilecektir.
- Dashboard asset seçebilecektir.
- Dashboard yayına alma, taslak, arşiv ve pasif durumlarını yönetebilecektir.
- Her component `ComponentDefinition` üzerinden tanımlanacaktır.
- Her sayfadaki gerçek component kullanımı `PageComponent` üzerinden yönetilecektir.
- Component ayarları, içerikleri ve veri kaynakları kontrollü JSON alanlarıyla tutulacaktır.

### 2.2. Yapılmayacaklar

- Kullanıcı dashboard üzerinden özel HTML/JS/CSS kodu yazamayacaktır.
- Frontend component kodu dashboard tarafından üretilmeyecektir.
- Veritabanına çalıştırılabilir kod kaydedilmeyecektir.
- Serbest ve kontrolsüz page builder davranışı kullanılmayacaktır.

### 2.3. Frontend Registry Mantığı

Frontend tarafında componentler registry mantığıyla eşleştirilecektir.

Örnek:

```text
hero-image              -> HeroImageComponent
hero-slider             -> HeroSliderComponent
stats-counter           -> StatsCounterComponent
testimonial-slider      -> TestimonialSliderComponent
feature-bento-grid      -> FeatureBentoGridComponent
pricing-table           -> PricingTableComponent
```

Dashboard yalnızca component key, içerik, ayar, asset, layout region ve sıralama bilgilerini yönetecektir.

---

## 3. Wertsoftware.Entities Ana Modül Yapısı

`Wertsoftware.Entities` katmanı aşağıdaki ana modüllerden oluşacaktır:

```text
Wertsoftware.Entities/
  Common/
  Content/
  PageBuilder/
  Assets/
  Corporate/
  Offerings/
  Projects/
  References/
  Blog/
  Contacts/
  Faq/
  Ai/
  Analytics/
  System/
```

Bu yapı, hem kurumsal site içeriğini hem de component builder, asset store, AI, analytics ve dashboard yönetim ihtiyaçlarını destekler.

---

## 4. Common Modülü

Common modülü tüm entityler tarafından kullanılacak ortak temel sınıfları ve enumları içerir.

```text
Common/
  BaseEntity.cs
  AuditableEntity.cs
  SeoMetadata.cs
  Enums/
    PublishStatus.cs
    RecordStatus.cs
```

### 4.1. BaseEntity

Tüm entityler için ortak `Id` alanını sağlar.

### 4.2. AuditableEntity

Oluşturulma, güncellenme, silinme ve concurrency bilgilerini tutar.

Temel alanlar:

- `CreatedAtUtc`
- `CreatedByUserId`
- `UpdatedAtUtc`
- `UpdatedByUserId`
- `IsDeleted`
- `DeletedAtUtc`
- `DeletedByUserId`
- `RowVersion`

### 4.3. SeoMetadata

Sayfa, blog, proje, hizmet ve kategori gibi SEO destekli içeriklerde kullanılır.

Temel alanlar:

- `MetaTitle`
- `MetaDescription`
- `MetaKeywords`
- `CanonicalUrl`
- `OgTitle`
- `OgDescription`
- `OgImageUrl`
- `Robots`
- `StructuredDataJson`

`SeoMetadata` ayrı tablo olarak değil, EF Core tarafında owned type mantığıyla ilgili entity içinde tutulmalıdır.

### 4.4. PublishStatus

Yayınlanabilir içeriklerde kullanılır.

- `Draft`
- `Published`
- `Scheduled`
- `Archived`

### 4.5. RecordStatus

Genel kayıt durumları için kullanılabilir.

- `Active`
- `Passive`
- `Deleted`

---

## 5. Content Modülü

Content modülü sayfaları, menüleri, yönlendirme kurallarını, duyuruları ve changelog kayıtlarını yönetir.

```text
Content/
  Page.cs
  PageRevision.cs
  MenuItem.cs
  RedirectRule.cs
  Announcement.cs
  ChangelogEntry.cs
  Enums/
    PageType.cs
    MenuItemTarget.cs
    RedirectType.cs
```

### 5.1. Page

Dashboard üzerinden yönetilebilen site sayfasını temsil eder.

Örnek sayfalar:

- Anasayfa
- Hakkımızda
- Hizmetlerimiz
- Projelerimiz
- Blog
- İletişim

Önemli alanlar:

- `Title`
- `Slug`
- `Summary`
- `PageType`
- `Status`
- `LayoutId`
- `Layout`
- `SeoMetadata`
- `IsHomePage`
- `IsSystemPage`
- `IsVisibleInSearch`
- `PublishedAtUtc`
- `ScheduledAtUtc`
- `Revisions`
- `Components`

### 5.2. PageRevision

Sayfanın geçmiş versiyonlarını tutar. Sayfa içeriği, layout bilgisi ve component sırası gibi bilgiler `SnapshotJson` alanında saklanabilir.

### 5.3. MenuItem

Header, footer, mobil veya sidebar menü yapılarını temsil eder.

### 5.4. RedirectRule

SEO açısından eski URL’den yeni URL’ye yönlendirme kurallarını tutar.

### 5.5. Announcement

Duyuru barı, bakım bildirimi veya kısa kampanya mesajları için kullanılır.

### 5.6. ChangelogEntry

Sistem veya ürün değişikliklerini yayınlamak için kullanılır.

---

## 6. PageBuilder Modülü

PageBuilder modülü sistemin kontrollü component builder altyapısının merkezidir.

```text
PageBuilder/
  Layout.cs
  LayoutRegion.cs
  ComponentCategory.cs
  ComponentDefinition.cs
  ComponentVariant.cs
  ComponentPreset.cs
  ComponentDataSourceDefinition.cs
  PageComponent.cs
  PageComponentRevision.cs
  Enums/
    ComponentWidth.cs
    ComponentVisibility.cs
    ComponentRenderType.cs
    ComponentDataSourceType.cs
```

### 6.1. Layout

Sayfanın ana iskeletini temsil eder.

Örnek layoutlar:

- `DefaultLayout`
- `LandingLayout`
- `BlogLayout`
- `ProjectDetailLayout`
- `FullWidthLayout`
- `SidebarLayout`

### 6.2. LayoutRegion

Layout içindeki yerleşim bölgelerini temsil eder.

Örnek regionlar:

- `Header`
- `Hero`
- `Main`
- `Sidebar`
- `BeforeFooter`
- `Footer`

### 6.3. ComponentCategory

Component kataloğundaki componentleri gruplandırır.

Örnek kategoriler:

- Hero
- Services
- Projects
- Trust
- Blog
- Pricing
- Media
- AI
- Dashboard

### 6.4. ComponentDefinition

Frontend tarafında önceden geliştirilmiş componentin sistemdeki tanımıdır.

Bu entity dashboard’a şu bilgileri sağlar:

- Component adı
- Frontend key değeri
- Kategori bilgisi
- Full width desteği
- Asset ihtiyacı
- Background/video desteği
- Min/max item sayısı
- Content schema
- Settings schema
- Data source schema
- Varsayılan içerik ve ayarlar

Önemli JSON alanları:

- `ContentSchemaJson`
- `SettingsSchemaJson`
- `DataSourceSchemaJson`
- `DefaultContentJson`
- `DefaultSettingsJson`
- `DefaultDataSourceJson`

### 6.5. ComponentVariant

Aynı componentin farklı görsel/davranış varyasyonlarını temsil eder.

Örnek:

```text
HeroImage
  - centered
  - split
  - minimal
  - with-floating-cards
```

### 6.6. ComponentPreset

Component için hazır içerik ve ayar şablonlarını temsil eder.

Örnek:

- Dark Hero Preset
- Gradient CTA Preset
- Corporate Stats Preset
- Simple FAQ Preset

### 6.7. ComponentDataSourceDefinition

Componentlerin desteklediği veri kaynaklarını tanımlar.

Örnek:

- `BlogList -> BlogPosts`
- `ProjectShowcase -> Projects`
- `ServiceGrid -> Services`
- `FaqAccordion -> FaqItems`
- `TestimonialSlider -> Testimonials`

### 6.8. PageComponent

Bir sayfada kullanılan gerçek component örneğini temsil eder.

Önemli alanlar:

- `PageId`
- `ComponentDefinitionId`
- `ComponentVariantId`
- `LayoutRegionId`
- `ParentComponentId`
- `SortOrder`
- `Status`
- `IsVisible`
- `Width`
- `Visibility`
- `ContentJson`
- `SettingsJson`
- `DataSourceJson`
- `StartAtUtc`
- `EndAtUtc`

### 6.9. PageComponentRevision

Component kullanımının geçmiş versiyonlarını tutar.

---

## 7. Component Kataloğu

Başlangıçta sistemde aşağıdaki componentler tanımlanabilir:

```text
Navigation / Layout
- Navbar
- MegaMenu
- Footer
- Breadcrumb
- AnnouncementBar
- CookieConsentBanner

Hero
- HeroImage
- HeroSlider
- VideoHero
- HeroWithDashboardPreview
- HeroWithCodePreview
- HeroWithStats
- HeroSplitContent
- HeroMinimal
- HeroGradientBackground
- HeroWithFloatingCards

Services / Features
- ServiceGrid
- ServiceDetailBlock
- FeatureGrid
- FeatureBentoGrid
- FeatureTabs
- BenefitsGrid
- IconFeatureCards
- ValuePropositionGrid
- WhyChooseUs
- UseCaseGrid
- CapabilityGrid

Projects / Portfolio / Case Study
- ProjectShowcase
- ProjectGrid
- ProjectCarousel
- CaseStudyList
- CaseStudyHighlight
- BeforeAfter
- GalleryGrid
- TechnologyStack
- CodePreview
- InteractiveDemo
- DashboardPreview
- ProductComparison

Trust / Social Proof
- StatsCounter
- TestimonialSlider
- TestimonialWall
- LogoCloud
- PartnerLogos
- ClientLogos
- RatingSummary
- CustomerStoryCards
- TrustBadges
- CertificationBadges

Process / Roadmap
- ProcessSteps
- Timeline
- RoadmapSection
- MilestoneGrid
- WorkflowDiagram
- HowItWorks
- DevelopmentProcess

Content / Blog / Resources
- BlogList
- BlogFeaturedPost
- BlogCategoryGrid
- BlogCommentList
- BlogCommentForm
- BlogCommentSummary
- FaqAccordion
- FaqSearch
- NewsletterForm
- ResourceCards
- DocumentationPreview
- ChangelogPreview

Pricing / Offer
- PricingTable
- PricingComparison
- PricingToggle
- QuoteRequestBlock
- PackageCards
- ServicePackageComparison

Media / Visual
- VideoSection
- ImageMasonry
- ImageCompare
- MapSection
- EmbedSection
- DeviceMockup
- ScreenshotCarousel

Corporate
- TeamSection
- CompanyValues
- ContactForm
- CallToAction

AI / Dashboard
- AiGeneratedContentBlock
- AiInsightCard
- AiSuggestionList
- AiAnalysisSummary
- AiChatAssistantEmbed
- AiSeoRecommendations
- AiContentScoreCard
- DynamicChart
- DashboardMetricCards
- DashboardActivityFeed
- DashboardNotificationPanel
- ContentPerformanceTable
- ComponentPerformanceChart
```

---

## 8. Assets Modülü

Assets modülü görsel, video, doküman, ikon, logo ve benzeri medya dosyalarını yönetir.

```text
Assets/
  Asset.cs
  AssetFolder.cs
  AssetVariant.cs
  AssetUsage.cs
  Enums/
    AssetType.cs
    StorageProvider.cs
    AssetUsageType.cs
```

### 8.1. Asset

Ana medya varlığıdır.

Önemli alanlar:

- `FileName`
- `OriginalFileName`
- `Title`
- `AltText`
- `Description`
- `AssetType`
- `StorageProvider`
- `MimeType`
- `FileExtension`
- `FileSizeInBytes`
- `Width`
- `Height`
- `DurationInSeconds`
- `StoragePath`
- `PublicUrl`
- `ThumbnailUrl`
- `Hash`
- `MetadataJson`

### 8.2. AssetFolder

Asset Store içindeki klasör yapısını temsil eder.

### 8.3. AssetVariant

Bir assetin farklı boyut, format veya kalite varyasyonlarını tutar.

Örnek varyasyonlar:

- original
- thumbnail
- mobile
- tablet
- desktop
- webp

### 8.4. AssetUsage

Bir assetin hangi entity veya component içinde kullanıldığını takip eder.

Generic yapı:

- `EntityType`
- `EntityId`
- `UsageType`
- `UsageContext`

Bu sayede bir asset silinmeden önce nerelerde kullanıldığı görülebilir.

---

## 9. Corporate Modülü

Corporate modülü Wertsoftware’nin kurumsal kimlik, iletişim, sosyal medya, değerler ve ekip bilgilerini yönetir.

```text
Corporate/
  CompanyProfile.cs
  CompanyContactInfo.cs
  SocialLink.cs
  CompanyValue.cs
  TeamMember.cs
  Enums/
    SocialPlatform.cs
    ContactInfoType.cs
```

### 9.1. CompanyProfile

Wertsoftware’nin ana kurumsal profil bilgisini tutar.

Önemli alanlar:

- `Name`
- `LegalName`
- `Slogan`
- `ShortDescription`
- `AboutText`
- `Mission`
- `Vision`
- `FoundedYear`
- `LogoAssetId`
- `DarkLogoAssetId`
- `FaviconAssetId`
- `CoverAssetId`
- `WebsiteUrl`
- `DefaultLanguage`

### 9.2. CompanyContactInfo

Telefon, e-posta, adres, WhatsApp, harita ve çalışma saatlerini tutar.

### 9.3. SocialLink

LinkedIn, GitHub, Instagram, YouTube, Medium gibi dış platform bağlantılarını tutar.

### 9.4. CompanyValue

Şirket değerlerini ve çalışma prensiplerini temsil eder.

### 9.5. TeamMember

Ekip üyeleri, kurucu veya temsilci bilgilerini tutar.

---

## 10. Offerings Modülü

Offerings modülü Wertsoftware’nin sunduğu hizmetleri, hizmet özelliklerini, paketlerini ve kullanım senaryolarını yönetir.

```text
Offerings/
  ServiceOffering.cs
  ServiceOfferingFeature.cs
  ServicePackage.cs
  ServicePackageFeature.cs
  UseCase.cs
  Enums/
    OfferingType.cs
    PricingModel.cs
    BillingPeriod.cs
```

### 10.1. ServiceOffering

Ana hizmet veya çözümü temsil eder.

Örnek hizmetler:

- Kurumsal Web Yazılımı
- Backend/API Geliştirme
- Mobil Uygulama Geliştirme
- Dashboard Geliştirme
- Elektronik Proje Geliştirme
- IoT Çözümleri
- Yazılım Danışmanlığı

### 10.2. ServiceOfferingFeature

Bir hizmetin özelliklerini, avantajlarını veya alt maddelerini temsil eder.

### 10.3. ServicePackage

Hizmetler için fiyat/kapsam paketlerini temsil eder.

### 10.4. ServicePackageFeature

Bir pakete dahil olan veya olmayan özellikleri temsil eder.

### 10.5. UseCase

Bir hizmetin hangi kullanım senaryolarında uygulanabileceğini açıklar.

---

## 11. Projects Modülü

Projects modülü yazılım, elektronik, IoT, backend/API, mobil uygulama, dashboard ve web projelerini yönetir.

```text
Projects/
  Project.cs
  ProjectCategory.cs
  ProjectImage.cs
  ProjectMetric.cs
  CaseStudy.cs
  Technology.cs
  ProjectTechnology.cs
  Enums/
    ProjectStatus.cs
```

### 11.1. Project

Ana proje entitysidir.

Önemli alanlar:

- `Title`
- `Slug`
- `ShortDescription`
- `Description`
- `ClientName`
- `IsClientVisible`
- `Status`
- `CoverAssetId`
- `PreviewAssetId`
- `LiveUrl`
- `RepositoryUrl`
- `DemoUrl`
- `StartedAtUtc`
- `CompletedAtUtc`
- `PublishedAtUtc`
- `IsFeatured`
- `SeoMetadata`

### 11.2. ProjectCategory

Projeleri kategorilere ayırır.

### 11.3. Technology

Projelerde kullanılan teknoloji, framework, araç veya platform bilgisini temsil eder.

### 11.4. ProjectTechnology

Project ile Technology arasındaki many-to-many ilişkiyi tutar.

### 11.5. ProjectImage

Projeye ait görsel, ekran görüntüsü, prototip resmi veya galeri görselini tutar.

### 11.6. ProjectMetric

Projeye ait ölçülebilir sonuçları temsil eder.

### 11.7. CaseStudy

Bir projenin problem, çözüm, süreç ve sonuç odaklı detaylı vaka analizini tutar.

---

## 12. References Modülü

References modülü müşterileri, firmaları, kurumları, iş ortaklarını ve müşteri yorumlarını yönetir.

```text
References/
  Reference.cs
  Testimonial.cs
  Enums/
    ReferenceType.cs
```

### 12.1. Reference

Müşteri, kurum, firma veya iş ortağı bilgisini temsil eder.

### 12.2. Testimonial

Müşteri yorumu, referans beyanı veya değerlendirme bilgisini temsil eder.

`Reference` ve `Testimonial` ayrı entitylerdir. Çünkü bir referans firma yorum vermemiş olabilir veya bir yorum belirli bir firmaya public olarak bağlanmak istenmeyebilir.

---

## 13. Blog Modülü

Blog modülü yazar, yazı, kategori, etiket, revizyon ve yorum yönetimini içerir.

```text
Blog/
  BlogAuthor.cs
  BlogPost.cs
  BlogCategory.cs
  BlogTag.cs
  BlogPostTag.cs
  BlogPostRevision.cs
  BlogComment.cs
  Enums/
    BlogPostStatus.cs
    BlogCommentStatus.cs
```

### 13.1. BlogAuthor

Blog yazılarını oluşturan yazar veya editör bilgisini temsil eder.

### 13.2. BlogCategory

Blog kategorilerini ve alt kategorileri temsil eder.

### 13.3. BlogTag

Blog etiketlerini temsil eder.

### 13.4. BlogPost

Ana blog yazısı entitysidir.

Önemli alanlar:

- `AuthorId`
- `CategoryId`
- `Title`
- `Slug`
- `Summary`
- `Content`
- `CoverAssetId`
- `SocialImageAssetId`
- `Status`
- `SeoMetadata`
- `ReadingTimeInMinutes`
- `ViewCount`
- `CommentCount`
- `AllowComments`
- `IsFeatured`
- `IsPinned`
- `PublishedAtUtc`
- `ScheduledAtUtc`

### 13.5. BlogPostTag

BlogPost ile BlogTag arasındaki many-to-many ilişkiyi tutar.

### 13.6. BlogPostRevision

Blog yazısının geçmiş versiyonlarını tutar.

### 13.7. BlogComment

Blog yazılarına gelen ziyaretçi veya admin yorumlarını temsil eder.

Yorum sistemi kuralları:

- Yorumlar otomatik yayınlanmamalıdır.
- İlk durum `Pending` olmalıdır.
- Admin onaylarsa `Approved` olmalıdır.
- Spam veya uygunsuz yorumlar `Spam` veya `Rejected` olabilir.
- `BlogPost.AllowComments` false ise yorum alınmamalıdır.
- IP ve UserAgent gibi teknik veriler KVKK/gizlilik metninde belirtilmelidir.

---

## 14. Contacts Modülü

Contacts modülü iletişim formları, proje/teklif talepleri ve newsletter aboneliklerini yönetir.

```text
Contacts/
  ContactRequest.cs
  ProjectRequest.cs
  NewsletterSubscriber.cs
  Enums/
    ContactRequestStatus.cs
    ProjectRequestStatus.cs
    NewsletterSubscriberStatus.cs
    RequestPriority.cs
    PreferredContactMethod.cs
```

### 14.1. ContactRequest

Genel iletişim formundan gelen mesajları temsil eder.

AI için önemli alanlar:

- `LeadScore`
- `AiSummary`
- `Priority`
- `IsSpam`

### 14.2. ProjectRequest

Proje başlatma, teklif alma veya detaylı iş talebi kayıtlarını temsil eder.

AI için önemli alanlar:

- `LeadScore`
- `AiSummary`
- `AiRecommendedNextAction`

### 14.3. NewsletterSubscriber

Blog, footer veya newsletter formlarından gelen e-posta aboneliklerini temsil eder.

`PreferencesJson` alanı ile konu/frekans tercihleri tutulabilir.

---

## 15. Faq Modülü

Faq modülü sıkça sorulan soruları ve soru kategorilerini yönetir.

```text
Faq/
  FaqCategory.cs
  FaqItem.cs
```

### 15.1. FaqCategory

FAQ kayıtlarını kategorilere ayırır.

### 15.2. FaqItem

Tekil soru-cevap kaydını temsil eder.

Önemli alanlar:

- `CategoryId`
- `ServiceOfferingId`
- `ProjectId`
- `Question`
- `Answer`
- `ShortAnswer`
- `SearchKeywords`
- `Status`
- `IsFeatured`
- `ViewCount`
- `HelpfulCount`
- `NotHelpfulCount`

---

## 16. Ai Modülü

Ai modülü içerik üretimi, dashboard analizi ve operasyonel destek için tasarlanmıştır.

```text
Ai/
  AiPromptTemplate.cs
  AiGenerationJob.cs
  AiGeneratedContent.cs
  AiInsight.cs
  AiUsageLog.cs
  Enums/
    AiGenerationStatus.cs
    AiContentReviewStatus.cs
    AiInsightType.cs
    AiOperationType.cs
```

### 16.1. AI Kullanım Alanları

#### İçerik Üretimi

- Blog taslağı oluşturma
- Blog başlığı önerme
- SEO title/description üretme
- Slug önerme
- Blog özet metni üretme
- Proje açıklaması üretme
- Hizmet açıklaması üretme
- Görseller için alt text üretme

#### Dashboard Analizi

- En çok okunan bloglara göre içerik önerisi
- En çok görüntülenen projelere göre öne çıkarılacak proje önerisi
- İletişim formlarına lead score üretme
- Spam olabilecek mesajları işaretleme
- SEO eksiklerini raporlama
- Ziyaretçi davranışına göre sayfa önerileri verme

#### Operasyonel Destek

- Admin için yardım asistanı
- Blog editöründe yazım düzeltme
- İçerik tonunu değiştirme
- Teknik metni sadeleştirme
- Log analizi
- Exception özeti çıkarma
- API dokümantasyonu taslağı oluşturma

### 16.2. AiPromptTemplate

Hazır prompt şablonlarını tutar.

### 16.3. AiGenerationJob

AI sağlayıcısına gönderilen her üretim, analiz veya işleme talebini takip eder.

### 16.4. AiGeneratedContent

AI tarafından üretilen ve admin onayına sunulacak içerikleri tutar.

### 16.5. AiInsight

AI tarafından üretilen analiz, öneri, skor veya uyarı bilgisini temsil eder.

### 16.6. AiUsageLog

AI kullanım miktarı, token sayısı, maliyet ve model takibi için kullanılır.

### 16.7. AI Güvenlik Notu

AI servislerine gönderilecek verilerde e-posta, telefon, IP, kullanıcı mesajları ve proje talepleri gibi hassas veriler dikkatli yönetilmelidir. Mümkün olduğunda servis katmanında veri maskeleme veya minimum veri gönderme yaklaşımı uygulanmalıdır.

---

## 17. Analytics Modülü

Analytics modülü public site, component builder, blog/proje/hizmet içerikleri ve dashboard özetleri için analitik verileri tutar.

```text
Analytics/
  PageViewStat.cs
  ComponentViewStat.cs
  ContentPerformanceSnapshot.cs
  DashboardMetricSnapshot.cs
  Enums/
    AnalyticsPeriod.cs
    TrafficSourceType.cs
    MetricTrendDirection.cs
```

### 17.1. Analytics Yaklaşımı

İlk aşamada ham ziyaretçi event logları tutulmayacaktır. Bunun yerine aggregate/snapshot analytics tutulacaktır.

Bu yaklaşımın avantajları:

- Daha sade veri modeli
- Daha az kişisel veri riski
- Daha düşük tablo büyümesi
- Dashboard için yeterli özet veri
- AI analizleri için uygun snapshot yapısı

### 17.2. PageViewStat

Sayfa bazlı görüntülenme ve trafik istatistiklerini tutar.

### 17.3. ComponentViewStat

Component bazlı görüntülenme, tıklama ve dönüşüm istatistiklerini tutar.

### 17.4. ContentPerformanceSnapshot

Blog, proje, hizmet, sayfa veya FAQ gibi içeriklerin performans özetini tutar.

### 17.5. DashboardMetricSnapshot

Dashboard üzerinde gösterilecek dönemsel metrik özetlerini tutar.

---

## 18. System Modülü

System modülü dashboard işlem geçmişini, admin bildirimlerini ve genel sistem ayarlarını yönetir.

```text
System/
  AuditLog.cs
  AdminNotification.cs
  SystemSetting.cs
  Enums/
    AuditActionType.cs
    AdminNotificationType.cs
    AdminNotificationStatus.cs
    AdminNotificationPriority.cs
```

### 18.1. AuditLog

Dashboard veya sistem üzerinde yapılan önemli işlemlerin geçmiş kaydını temsil eder.

Örnek kayıtlar:

- Admin blog yazısı oluşturdu.
- Admin anasayfaya component ekledi.
- Admin bir sayfayı yayına aldı.
- Admin bir asset sildi.
- Admin AI ile blog taslağı oluşturdu.

### 18.2. AdminNotification

Admin panelinde gösterilecek bildirimleri temsil eder.

Örnek bildirimler:

- Yeni iletişim talebi geldi.
- Yeni proje talebi geldi.
- Yeni blog yorumu onay bekliyor.
- AI yeni SEO önerisi oluşturdu.
- Background işlem başarısız oldu.

### 18.3. SystemSetting

Dashboard üzerinden yönetilebilecek genel sistem ayarlarını temsil eder.

Örnek ayarlar:

- `site.maintenanceMode`
- `blog.comments.enabled`
- `ai.features.enabled`
- `dashboard.defaultPageSize`
- `site.defaultLanguage`

Hassas ayarlar mümkün olduğunca veritabanı yerine environment variable veya secret manager ile yönetilmelidir.

---

## 19. JSON Alanları İçin Genel Kural

JSON alanlar sadece esnek yapı gerektiren ayar, içerik, snapshot ve metadata alanlarında kullanılmalıdır.

### 19.1. JSON Kullanılacak Alanlar

- `ComponentDefinition.ContentSchemaJson`
- `ComponentDefinition.SettingsSchemaJson`
- `ComponentDefinition.DataSourceSchemaJson`
- `ComponentDefinition.DefaultContentJson`
- `ComponentDefinition.DefaultSettingsJson`
- `PageComponent.ContentJson`
- `PageComponent.SettingsJson`
- `PageComponent.DataSourceJson`
- `PageRevision.SnapshotJson`
- `PageComponentRevision.SnapshotJson`
- `AiGenerationJob.InputJson`
- `AiGenerationJob.OutputJson`
- `AiGeneratedContent.MetadataJson`
- `AiInsight.MetadataJson`
- `ContentPerformanceSnapshot.SnapshotJson`
- `DashboardMetricSnapshot.SnapshotJson`

### 19.2. Normal Kolon Kalması Gereken Alanlar

- `Title`
- `Slug`
- `Status`
- `SortOrder`
- `PageId`
- `LayoutId`
- `LayoutRegionId`
- `ComponentDefinitionId`
- `AssetId`
- `PublishedAtUtc`
- `CreatedAtUtc`
- `UpdatedAtUtc`
- `IsActive`
- `IsVisible`

Filtreleme, sıralama, ilişki veya raporlama yapılacak alanlar JSON içine gömülmemelidir.

---

## 20. Generic Target Yaklaşımı

Bazı modüllerde doğrudan foreign key yerine generic target yaklaşımı kullanılacaktır.

Örnek alanlar:

```csharp
public string? TargetEntityType { get; set; }
public Guid? TargetEntityId { get; set; }
```

Bu yaklaşım şu modüllerde kullanılır:

- AI
- Analytics
- AssetUsage
- AuditLog
- AdminNotification

Çünkü bu kayıtlar birçok farklı entity türüyle ilişkili olabilir:

- `Page`
- `PageComponent`
- `BlogPost`
- `Project`
- `ServiceOffering`
- `ContactRequest`
- `ProjectRequest`
- `BlogComment`
- `FaqItem`
- `Asset`

Bu yaklaşım entity modelini daha esnek tutar.

---

## 21. İlk DbContext ve Mapping Notları

Bu dokümandaki entityler tamamlandıktan sonra `DbContext` tarafında şu kararlar uygulanmalıdır:

- `SeoMetadata` owned type olarak map edilmelidir.
- JSON alanlar PostgreSQL tarafında `jsonb` olarak map edilebilir.
- Slug alanları için uygun unique indexler oluşturulmalıdır.
- Soft delete için `IsDeleted` filtreleri değerlendirilebilir.
- `RowVersion` concurrency token olarak map edilmelidir.
- Many-to-many ilişki entityleri açık olarak kullanılmalıdır:
  - `BlogPostTag`
  - `ProjectTechnology`
- Generic target ilişkilerinde foreign key zorlanmamalıdır.
- Asset ilişkilerinde silme davranışı dikkatli ayarlanmalıdır.
- PageBuilder ilişkilerinde cascade delete kontrollü kullanılmalıdır.

---

## 22. Geliştirme Sırası Önerisi

Entity katmanı hazırlandıktan sonra önerilen teknik ilerleme sırası:

```text
1. DbContext içine DbSet tanımlarını ekle.
2. Entity configuration sınıflarını oluştur.
3. Owned type ve jsonb mapping ayarlarını yap.
4. Index ve unique constraint kurallarını belirle.
5. Migration oluştur.
6. Build/test çalıştır.
7. İlk seed verilerini planla:
   - Layout
   - LayoutRegion
   - ComponentCategory
   - ComponentDefinition
   - CompanyProfile
   - Page
8. Repository/Service katmanına geç.
9. Dashboard API endpointlerini sırayla oluştur.
10. Frontend component registry ile API response yapısını eşleştir.
```

---

## 23. Önerilen Seed Verileri

İlk seed verilerinde şu kayıtlar oluşturulabilir:

### Layout

- Default Layout
- Landing Layout
- Blog Layout
- Project Detail Layout
- Full Width Layout

### LayoutRegion

- Header
- Hero
- Main
- Sidebar
- BeforeFooter
- Footer

### ComponentCategory

- Navigation
- Hero
- Services
- Projects
- Trust
- Process
- Blog
- Pricing
- Media
- Corporate
- AI
- Dashboard

### ComponentDefinition

Başlangıç için en az şu componentler seed edilebilir:

- HeroImage
- HeroSlider
- ServiceGrid
- ProjectShowcase
- StatsCounter
- TestimonialSlider
- BlogList
- FaqAccordion
- ContactForm
- CallToAction
- LogoCloud
- TechnologyStack
- FeatureBentoGrid
- PricingTable
- NewsletterForm
- AiInsightCard
- DashboardMetricCards

---

## 24. Dokümantasyon Yapısı Önerisi

Bu dosya ana domain model dokümanı olarak kullanılmalıdır.

Önerilen docs yapısı:

```text
wertsoftware.docs/
  README.md
  architecture/
    overview.md
    backend-solution-structure.md
    entities-domain-model.md
    controlled-component-builder.md
    database-mapping-notes.md
  components/
    component-catalog.md
    component-definition-schema.md
  ai/
    ai-usage-scenarios.md
    ai-data-safety.md
  analytics/
    analytics-model.md
  decisions/
    adr-0001-controlled-component-builder.md
    adr-0002-json-fields-in-pagebuilder.md
    adr-0003-asset-store.md
```

Bu projede dokümantasyon formatı olarak Markdown kullanılmalıdır. Markdown; Git ile takip edilebilir, VS Code içinde kolay düzenlenir, GitHub/GitLab üzerinde doğal render edilir, ekip çalışmasına uygundur ve teknik projelerde docs-as-code yaklaşımı için idealdir.

---

## 25. Sonuç

Wertsoftware.Entities katmanı artık sadece basit bir tanıtım sitesi entity seti değildir. Bu yapı; controlled component builder, asset store, kurumsal içerik yönetimi, blog, proje/referans yönetimi, iletişim talepleri, AI destekli içerik/analiz, analytics ve admin sistem yönetimi için genişletilebilir bir domain modeli sağlar.

Bu kararlar doğrultusunda Wertsoftware projesi şu hedefe evrilmiştir:

> Dashboard üzerinden yönetilebilen, component tabanlı, AI destekli, kurumsal yazılım ve elektronik proje tanıtım platformu.

