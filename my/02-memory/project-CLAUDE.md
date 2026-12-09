<!-- i18n-source: 02-memory/project-CLAUDE.md -->
<!-- i18n-source-sha: ac9ee17 -->
<!-- i18n-date: 2026-12-09 -->

# Project Configuration

<a id="project-overview"></a>

## Project အကျဉ်းချုပ်
- **နာမည်**: E-commerce Platform
- **Tech Stack**: Node.js, PostgreSQL, React 18, Docker
- **Team အရွယ်အစား**: Developer 5 ယောက်
- **Deadline**: Q4 2025

## Architecture
@docs/architecture.md
@docs/api-standards.md
@docs/database-schema.md

<a id="development-standards"></a>

## Development စံနှုန်းတွေ

### Code Style
- Formatting အတွက် Prettier ကို သုံးပါ
- Airbnb config နဲ့ ESLint ကို သုံးပါ
- Line အရှည် အများဆုံး: 100 character
- 2-space indentation ကို သုံးပါ

<a id="naming-conventions"></a>

### Naming Convention တွေ
- **Files**: kebab-case (user-controller.js)
- **Classes**: PascalCase (UserService)
- **Functions/Variables**: camelCase (getUserById)
- **Constants**: UPPER_SNAKE_CASE (API_BASE_URL)
- **Database Tables**: snake_case (user_accounts)

### Git Workflow
- Branch နာမည်တွေ: `feature/description` ဒါမှမဟုတ် `fix/description`
- Commit message တွေ: Conventional commits အတိုင်း ရေးပါ
- Merge မလုပ်ခင် PR လိုအပ်ပါတယ်
- CI/CD check အားလုံး pass ဖြစ်ရပါမယ်
- အနည်းဆုံး approval 1 ခု လိုအပ်ပါတယ်

<a id="testing-requirements"></a>

### Testing လိုအပ်ချက်တွေ
- အနည်းဆုံး code coverage 80%
- Critical path အားလုံးမှာ test ရှိရပါမယ်
- Unit test တွေအတွက် Jest ကို သုံးပါ
- E2E test တွေအတွက် Cypress ကို သုံးပါ
- Test ဖိုင်နာမည်တွေ: `*.test.ts` ဒါမှမဟုတ် `*.spec.ts`

<a id="api-standards"></a>

### API စံနှုန်းတွေ
- RESTful endpoint တွေပဲ သုံးပါ
- JSON request/response
- HTTP status code တွေကို မှန်မှန်ကန်ကန် သုံးပါ
- API endpoint တွေကို version ခွဲပါ: `/api/v1/`
- Endpoint အားလုံးကို ဥပမာတွေနဲ့ document လုပ်ပါ

### Database
- Schema ပြောင်းလဲမှုတွေအတွက် migration တွေကို သုံးပါ
- Credential တွေကို ဘယ်တော့မှ hardcode မလုပ်ပါနဲ့
- Connection pooling ကို သုံးပါ
- Development မှာ query logging ကို ဖွင့်ထားပါ
- ပုံမှန် backup လုပ်ဖို့ လိုအပ်ပါတယ်

### Deployment
- Docker-based deployment
- Kubernetes orchestration
- Blue-green deployment strategy
- မအောင်မြင်ရင် အလိုအလျောက် rollback လုပ်ပါ
- Deploy မလုပ်ခင် database migration တွေကို run ပါ

<a id="common-commands"></a>

## အသုံးများတဲ့ Command တွေ

| Command | ရည်ရွယ်ချက် |
|---------|---------|
| `npm run dev` | Development server ကို စတင်ပါ |
| `npm test` | Test suite ကို run ပါ |
| `npm run lint` | Code style ကို စစ်ပါ |
| `npm run build` | Production အတွက် build လုပ်ပါ |
| `npm run migrate` | Database migration တွေကို run ပါ |

<a id="team-contacts"></a>

## Team ဆက်သွယ်ရန်
- Tech Lead: Sarah Chen (@sarah.chen)
- Product Manager: Mike Johnson (@mike.j)
- DevOps: Alex Kim (@alex.k)

<a id="known-issues--workarounds"></a>

## သိထားတဲ့ Issue တွေနဲ့ ဖြေရှင်းနည်းတွေ
- Peak hour တွေမှာ PostgreSQL connection pooling ကို 20 အထိပဲ ကန့်သတ်ထားပါတယ်
- ဖြေရှင်းနည်း: Query queuing ကို implement လုပ်ပါ
- Safari 14 မှာ async generator တွေနဲ့ compatibility ပြဿနာတွေ ရှိပါတယ်
- ဖြေရှင်းနည်း: Babel transpiler ကို သုံးပါ

<a id="related-projects"></a>

## ဆက်စပ် Project တွေ
- Analytics Dashboard: `/projects/analytics`
- Mobile App: `/projects/mobile`
- Admin Panel: `/projects/admin`

---
**Last Updated**: August 4, 2026
**Claude Code Version**: 2.1.220
**Sources**:
- https://code.claude.com/docs/en/memory
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
