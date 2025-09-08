kubero token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiIyIiwidXNlcm5hbWUiOiJhZG1pbiIsInJvbGUiOiJhZG1pbiIsInVzZXJHcm91cHMiOlsiZXZlcnlvbmUiLCJhZG1pbiJdLCJwZXJtaXNzaW9ucyI6W10sInN0cmF0ZWd5IjoidG9rZW4iLCJpYXQiOjE3NTcyOTY0NTQsImV4cCI6MTc1NzMzMjQ1NH0.GhWmznBAn5qaeA6yrER7ETDvKMu0vuWn3greNoHyygk
kubero app url : 116.203.246.217:2000
kubero api : http://116.203.246.217:2000/api/docs

hcloud deja present si besoin d'infos et ssh accessible
via cle ~/.ssh/unsightly-unicorn-k0kk80k4s0gkkoscww4c4gcw.key en root@
mcp github deja installé pour kilocode, sinon tu en installes un et tu sais comment te raccorder au github ou le remote repo sera o3c-margolespattesroses
token cloudflare 
Cloudflare : 
4GPuU5xmzuh-8HXS8Wk3Imdg6zwsBXzQ3r5JsL67

Zone IDs ori3com.cloud cloudflare
5a22c18b316e5695060d4b9aeacdae7e

Mais y'a aussi le mcp-server cloudflare installé et si le trouves pas et bien tu en installes un deja fait officiel aussi

OKR : avoir le mvp 100% fonctionnel sur *.margolespattesroses.ori3com.cloud configuré sur cloudflare , installé sur le cluster ou se trouve kubero
KR1 : Tu modifier ebidemment les urls dans les ex dans le blueprint pour qu'elles refletent *.margilespattesroses.ori3com.cloud
KR2 : utiliser les templates deja presents dans kubero pour creer un pipeline margolespattesroses.ori3com.cloud dans kubero
KR3 : tester via un acces browserless (la solution est dans kubero aussi) pour verifier que la solution pour margolespattesroses.ori3com.cloud est fonctionnelle au travers des differents elements dans le blueprint qui suit


# 🎯 **BLUEPRINT COMPLET - AI MARKETING OPS PLATFORM**

## **ARCHITECTURE TECHNIQUE**

### **�� STACK RECOMMANDÉ**
```yaml
Backend: Node.js + Express + TypeScript
Frontend: Next.js 14 + React + Tailwind
Database: PostgreSQL + Prisma ORM
Queue: Redis + Bull
APIs: REST + GraphQL (pour frontend)
Déploiement: Docker + Docker Compose
```

---

## **🔧 CONFIGURATION INITIALE**

### **1. Variables d'Environnement (.env)**
```bash
# APIs Core
SEO_PANEL_API_KEY=your_seo_panel_key
SEO_PANEL_SECRET=your_seo_panel_secret
SEO_PANEL_BASE_URL=http://your-seo-panel.com/api

POSTIZ_API_KEY=your_postiz_api_key
POSTIZ_BASE_URL=https://your-postiz-instance.com/public/v1

N8N_API_KEY=your_n8n_api_key
N8N_BASE_URL=https://your-n8n-instance.com/api/v1

METABASE_USERNAME=your_metabase_user
METABASE_PASSWORD=your_metabase_pass
METABASE_BASE_URL=https://your-metabase.com/api

# Cloudflare DNS Auto-Config
CLOUDFLARE_API_TOKEN=your_cloudflare_token
CLOUDFLARE_ZONE_ID=your_zone_id_for_ori3com_cloud
CLOUDFLARE_EMAIL=your_cloudflare_email

# Hostinger CMS (via script injection)
HOSTINGER_SITE_ID=your_site_id
HOSTINGER_WEBHOOK_SECRET=generate_random_secret

# OpenAI pour IA recommendations
OPENAI_API_KEY=your_openai_key

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/ai_marketing_ops

# Redis
REDIS_URL=redis://localhost:6379
```

### **2. Docker Compose Setup**
```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    env_file:
      - .env
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: ai_marketing_ops
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  # Services externes (à déployer séparément)
  seo-panel:
    image: seopanel/seopanel:latest
    ports:
      - "8080:80"
    volumes:
      - seo_panel_data:/var/www/html

  postiz:
    image: ghcr.io/gitroomhq/postiz-app:latest
    ports:
      - "4200:4200"
    environment:
      - DATABASE_URL=postgresql://...
    volumes:
      - postiz_data:/uploads

volumes:
  postgres_data:
  redis_data:
  seo_panel_data:
  postiz_data:
```

---

## **🏗️ STRUCTURE PROJET**

```
/ai-marketing-ops-platform/
├── src/
│   ├── api/                    # API Routes
│   │   ├── analysis/          # Endpoints analyse
│   │   ├── actions/           # Endpoints actions
│   │   ├── cloudflare/        # DNS management
│   │   └── webhooks/          # Hostinger CMS hooks
│   ├── lib/                   # Librairies core
│   │   ├── connectors/        # API clients
│   │   ├── ai/               # IA recommendations
│   │   ├── workflows/        # Engine actions
│   │   └── cloudflare/       # DNS automation
│   ├── components/           # React components
│   ├── pages/               # Next.js pages
│   └── types/               # TypeScript types
├── scripts/                 # Scripts déploiement
├── docs/                   # Documentation
└── docker/                # Dockerfiles custom
```

---

## **🔌 CONNECTEURS API**

### **1. SEO Panel Connector**
```typescript
// src/lib/connectors/seo-panel.ts
export class SEOPanelClient {
  private baseURL = process.env.SEO_PANEL_BASE_URL!;
  private apiKey = process.env.SEO_PANEL_API_KEY!;
  private secret = process.env.SEO_PANEL_SECRET!;

  async getWebsiteAudit(websiteId: string) {
    return this.request('/website/getReportById', {
      id: websiteId,
      from_time: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000).toISOString(),
      to_time: new Date().toISOString()
    });
  }

  async getKeywords(websiteId: string) {
    return this.request('/keyword/getKeywordsByWebsite', {
      website_id: websiteId
    });
  }

  private async request(endpoint: string, params: any) {
    const paramList = {
      SP_API_KEY: this.apiKey,
      API_SECRET: this.secret,
      category: endpoint.split('/')[1],
      action: endpoint.split('/')[2],
      ...params
    };

    const response = await fetch(`${this.baseURL}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams(paramList)
    });

    return response.json();
  }
}
```

### **2. Postiz Connector**
```typescript
// src/lib/connectors/postiz.ts
export class PostizClient {
  private baseURL = process.env.POSTIZ_BASE_URL!;
  private apiKey = process.env.POSTIZ_API_KEY!;

  async getPosts(params: { startDate: string; endDate: string }) {
    const response = await fetch(`${this.baseURL}/posts?${new URLSearchParams(params)}`, {
      headers: { 'Authorization': this.apiKey }
    });
    return response.json();
  }

  async createPost(postData: {
    content: string;
    publishDate: string;
    integrations: string[];
  }) {
    const response = await fetch(`${this.baseURL}/posts`, {
      method: 'POST',
      headers: {
        'Authorization': this.apiKey,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify(postData)
    });
    return response.json();
  }

  async getAnalytics(integrationId: string) {
    const response = await fetch(`${this.baseURL}/analytics/${integrationId}`, {
      headers: { 'Authorization': this.apiKey }
    });
    return response.json();
  }
}
```

### **3. Cloudflare DNS Automation**
```typescript
// src/lib/cloudflare/dns-manager.ts
export class CloudflareDNSManager {
  private apiToken = process.env.CLOUDFLARE_API_TOKEN!;
  private zoneId = process.env.CLOUDFLARE_ZONE_ID!;
  private baseURL = 'https://api.cloudflare.com/client/v4';

  async createSubdomain(subdomain: string, target: string) {
    const recordName = `${subdomain}.margolespattesroses.ori3com.cloud`;
    
    const response = await fetch(`${this.baseURL}/zones/${this.zoneId}/dns_records`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.apiToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        type: 'CNAME',
        name: recordName,
        content: target,
        proxied: true,
        ttl: 1
      })
    });

    return response.json();
  }

  async updateSubdomain(recordId: string, newTarget: string) {
    const response = await fetch(`${this.baseURL}/zones/${this.zoneId}/dns_records/${recordId}`, {
      method: 'PUT',
      headers: {
        'Authorization': `Bearer ${this.apiToken}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        content: newTarget
      })
    });

    return response.json();
  }

  async listSubdomains() {
    const response = await fetch(`${this.baseURL}/zones/${this.zoneId}/dns_records?name=*.margolespattesroses.ori3com.cloud`, {
      headers: { 'Authorization': `Bearer ${this.apiToken}` }
    });

    return response.json();
  }
}
```

---

## **🧠 MOTEUR D'ANALYSE & RECOMMANDATIONS**

### **1. Analyse Engine**
```typescript
// src/lib/ai/analysis-engine.ts
export class AnalysisEngine {
  async analyzeCoherence(seoData: any, socialData: any) {
    const coherenceScore = await this.calculateCoherenceScore(seoData, socialData);
    const recommendations = await this.generateRecommendations(coherenceScore);
    
    return {
      score: coherenceScore,
      recommendations,
      issues: this.identifyIssues(seoData, socialData),
      opportunities: this.identifyOpportunities(seoData, socialData)
    };
  }

  private async calculateCoherenceScore(seoData: any, socialData: any) {
    // Algorithme de scoring basé sur :
    // - Alignement mots-clés SEO vs hashtags social
    // - Cohérence tone of voice
    // - Synchronisation timing publications
    // - Alignement visuels/textes
    
    const keywordAlignment = this.compareKeywords(
      seoData.keywords, 
      socialData.hashtags
    );
    
    const toneAlignment = await this.analyzeToneAlignment(
      seoData.content,
      socialData.posts
    );

    return {
      overall: (keywordAlignment + toneAlignment) / 2,
      breakdown: {
        keywords: keywordAlignment,
        tone: toneAlignment,
        timing: this.analyzeTimingAlignment(seoData, socialData),
        visual: this.analyzeVisualAlignment(seoData, socialData)
      }
    };
  }

  private async generateRecommendations(analysis: any) {
    const prompt = `Analyse la cohérence SEO/Social suivante et génère des recommandations concrètes:
    
Score global: ${analysis.overall}/100
Détails: ${JSON.stringify(analysis.breakdown)}

Génère 5 recommandations actionables classées par priorité.`;

    const response = await openai.chat.completions.create({
      model: "gpt-4",
      messages: [{ role: "user", content: prompt }],
      response_format: { type: "json_object" }
    });

    return JSON.parse(response.choices[0].message.content!);
  }
}
```

### **2. Action Workflows**
```typescript
// src/lib/workflows/action-engine.ts
export class ActionEngine {
  async executeActions(recommendations: Recommendation[]) {
    const results = [];
    
    for (const rec of recommendations) {
      if (rec.approved) {
        const result = await this.executeAction(rec);
        results.push(result);
        
        // Log pour monitoring
        await this.logAction(rec, result);
      }
    }
    
    return results;
  }

  private async executeAction(recommendation: Recommendation) {
    switch (recommendation.type) {
      case 'SEO_UPDATE':
        return this.executeSEOAction(recommendation);
      case 'SOCIAL_UPDATE':
        return this.executeSocialAction(recommendation);
      case 'DNS_CONFIG':
        return this.executeDNSAction(recommendation);
      default:
        throw new Error(`Unknown action type: ${recommendation.type}`);
    }
  }

  private async executeSEOAction(rec: Recommendation) {
    // Pour Hostinger CMS, on utilise l'injection de script
    const script = this.generateSEOScript(rec.changes);
    return this.injectScriptToHostinger(script);
  }

  private async executeSocialAction(rec: Recommendation) {
    const postizClient = new PostizClient();
    
    if (rec.action === 'CREATE_POST') {
      return postizClient.createPost(rec.postData);
    }
    
    if (rec.action === 'UPDATE_SCHEDULE') {
      return postizClient.updateSchedule(rec.scheduleData);
    }
  }

  private async executeDNSAction(rec: Recommendation) {
    const dnsManager = new CloudflareDNSManager();
    
    if (rec.action === 'CREATE_SUBDOMAIN') {
      return dnsManager.createSubdomain(
        rec.subdomain, 
        rec.target
      );
    }
  }
}
```

---

## **🌐 HOSTINGER CMS INTEGRATION**

### **1. Script d'Injection (Hostinger Website Builder)**
```typescript
// src/lib/hostinger/cms-injector.ts
export class HostingerCMSInjector {
  async injectSEOScript(changes: SEOChanges) {
    // Génère un script qui modifie le DOM côté client
    const script = `
      <script>
        // Attendre que le DOM soit chargé
        document.addEventListener('DOMContentLoaded', function() {
          ${this.generateMetaUpdates(changes.meta)}
          ${this.generateContentUpdates(changes.content)}
          ${this.generateSchemaUpdates(changes.schema)}
          
          // Notifier le serveur que les changements sont appliqués
          fetch('${process.env.WEBHOOK_URL}/hostinger/changes-applied', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ 
              timestamp: Date.now(),
              changes: ${JSON.stringify(changes)}
            })
          });
        });
      </script>
    `;

    return this.deployScript(script);
  }

  private generateMetaUpdates(metaChanges: any) {
    return `
      // Mise à jour meta tags
      ${metaChanges.title ? `document.title = '${metaChanges.title}';` : ''}
      ${metaChanges.description ? `
        const metaDesc = document.querySelector('meta[name="description"]');
        if (metaDesc) metaDesc.content = '${metaChanges.description}';
      ` : ''}
      ${metaChanges.keywords ? `
        const metaKeywords = document.querySelector('meta[name="keywords"]');
        if (metaKeywords) metaKeywords.content = '${metaChanges.keywords}';
      ` : ''}
    `;
  }

  private generateContentUpdates(contentChanges: any) {
    return `
      // Mise à jour contenu
      ${contentChanges.h1 ? `
        const h1 = document.querySelector('h1');
        if (h1) h1.textContent = '${contentChanges.h1}';
      ` : ''}
      
      // Mise à jour alt tags images
      ${contentChanges.altTexts ? contentChanges.altTexts.map((alt: any, i: number) => `
        const img${i} = document.querySelector('img[src*="${alt.selector}"]');
        if (img${i}) img${i}.alt = '${alt.text}';
      `).join('') : ''}
    `;
  }

  private async deployScript(script: string) {
    // Dans Hostinger Website Builder:
    // 1. Aller dans Settings → Integrations
    // 2. Ajouter le script dans "Custom Code" section
    // 3. Pour l'automation, utiliser l'API Hostinger si disponible
    
    console.log('Script à déployer manuellement dans Hostinger:');
    console.log(script);
    
    // Alternative: webhook pour notification manuelle
    await this.notifyManualDeployment(script);
    
    return { success: true, script, manual: true };
  }
}
```

### **2. Webhook Handler pour Hostinger**
```typescript
// src/api/webhooks/hostinger.ts
export async function POST(req: Request) {
  const body = await req.json();
  
  if (body.type === 'changes-applied') {
    // Marquer les changements comme appliqués
    await db.seoChange.update({
      where: { id: body.changeId },
      data: { status: 'APPLIED', appliedAt: new Date() }
    });
    
    // Programmer un check d'impact dans 24h
    await scheduleImpactCheck(body.changeId);
  }

  return Response.json({ success: true });
}
```

---

## **📊 API ROUTES PRINCIPALES**

### **1. Analyse Dashboard**
```typescript
// src/api/dashboard/route.ts
export async function GET() {
  const [seoData, socialData, analyticsData] = await Promise.all([
    seoPanel.getWebsiteAudit(WEBSITE_ID),
    postiz.getPosts({ 
      startDate: thirtyDaysAgo,
      endDate: today 
    }),
    metabase.getCard(DASHBOARD_CARD_ID)
  ]);

  const analysis = await analysisEngine.analyzeCoherence(seoData, socialData);
  
  return Response.json({
    seo: seoData,
    social: socialData,
    analytics: analyticsData,
    coherence: analysis,
    recommendations: analysis.recommendations
  });
}
```

### **2. Actions Workflow**
```typescript
// src/api/actions/execute/route.ts
export async function POST(req: Request) {
  const { recommendationIds, approvals } = await req.json();
  
  // Valider les approbations
  const approvedRecs = await db.recommendation.findMany({
    where: { 
      id: { in: recommendationIds },
      status: 'PENDING_APPROVAL'
    }
  });

  // Marquer comme approuvées
  await db.recommendation.updateMany({
    where: { id: { in: recommendationIds } },
    data: { status: 'APPROVED', approvedAt: new Date() }
  });

  // Exécuter via queue Redis
  for (const rec of approvedRecs) {
    await actionQueue.add('execute-recommendation', {
      recommendationId: rec.id,
      priority: rec.priority
    });
  }

  return Response.json({ 
    success: true, 
    executingCount: approvedRecs.length 
  });
}
```

### **3. DNS Auto-Configuration**
```typescript
// src/api/cloudflare/subdomain/route.ts
export async function POST(req: Request) {
  const { subdomain, target, project } = await req.json();
  
  const dnsManager = new CloudflareDNSManager();
  
  try {
    // Créer le sous-domaine
    const result = await dnsManager.createSubdomain(subdomain, target);
    
    // Sauvegarder en DB
    await db.subdomain.create({
      data: {
        name: `${subdomain}.margolespattesroses.ori3com.cloud`,
        target,
        project,
        cloudflareRecordId: result.result.id,
        status: 'ACTIVE'
      }
    });

    return Response.json({ 
      success: true, 
      subdomain: `${subdomain}.margolespattesroses.ori3com.cloud`,
      recordId: result.result.id
    });
    
  } catch (error) {
    return Response.json({ 
      success: false, 
      error: error.message 
    }, { status: 500 });
  }
}
```

---

## **🚀 DÉPLOIEMENT RAPIDE**

### **1. Script d'Installation**
```bash
#!/bin/bash
# scripts/deploy.sh

echo "🚀 Déploiement AI Marketing Ops Platform..."

# 1. Clone et setup
git clone https://github.com/your-repo/ai-marketing-ops-platform.git
cd ai-marketing-ops-platform

# 2. Configuration environnement
cp .env.example .env
echo "⚙️ Configurez vos variables dans .env avant de continuer"
read -p "Appuyez sur Entrée quand c'est fait..."

# 3. Installation dépendances
npm install

# 4. Base de données
docker-compose up -d postgres redis
npx prisma migrate deploy
npx prisma generate

# 5. Build et démarrage
npm run build
docker-compose up -d

echo "✅ Platform déployée sur http://localhost:3000"
echo "📋 N'oubliez pas de configurer manuellement:"
echo "   - Scripts SEO Panel + Postiz + N8N + Metabase"
echo "   - Tokens Cloudflare DNS"
echo "   - Injection scripts dans Hostinger Website Builder"
```

### **2. Configuration Checklist**
```yaml
# Checklist post-déploiement
Tasks:
  - [ ] Configurer SEO Panel avec vos sites
  - [ ] Setup Postiz avec comptes sociaux
  - [ ] Configurer N8N workflows
  - [ ] Setup Metabase dashboards
  - [ ] Obtenir token Cloudflare + Zone ID
  - [ ] Tester création sous-domaine DNS
  - [ ] Configurer Hostinger Website Builder scripts
  - [ ] Test complet workflow analyse → action
  - [ ] Setup monitoring & alertes
  - [ ] Backup strategy
```

---

## **⚡ UTILISATION RAPIDE**

### **1. Premier Workflow Test**
```bash
# Test analyse
curl -X GET http://localhost:3000/api/dashboard

# Test création sous-domaine
curl -X POST http://localhost:3000/api/cloudflare/subdomain \
  -H "Content-Type: application/json" \
  -d '{"subdomain": "test", "target": "your-hostinger-site.com", "project": "test-project"}'

# Test exécution actions
curl -X POST http://localhost:3000/api/actions/execute \
  -H "Content-Type: application/json" \
  -d '{"recommendationIds": ["rec_123"], "approvals": {"rec_123": true}}'
```

### **2. Interface Principale**
```typescript
// Interface React pour contrôle complet
<Dashboard>
  <AnalysisPanel seoData={seo} socialData={social} coherence={analysis} />
  <RecommendationsPanel 
    recommendations={recs} 
    onApprove={handleApproval}
    onExecute={handleExecution}
  />
  <SubdomainManager 
    onCreateSubdomain={handleSubdomainCreate}
    existingSubdomains={subdomains}
  />
  <ActionMonitor 
    activeActions={actions}
    completedActions={completed}
  />
</Dashboard>
```

---

## **🎯 RÉSULTAT FINAL**

**Vous obtenez une plateforme complète qui :**

✅ **Analyse** SEO + Social automatiquement  
✅ **Recommande** actions IA intelligentes  
✅ **Exécute** changements avec validation  
✅ **Gère** sous-domaines Cloudflare auto  
✅ **Modifie** Hostinger CMS via scripts  
✅ **Optimise** Postiz social media  
✅ **Monitore** impact en temps réel

**Temps d'implémentation estimé : 2-3 semaines avec ce blueprint.**

**Voulez-vous que je détaille une partie spécifique ou que je génère des fichiers de code prêts à utiliser ?**
