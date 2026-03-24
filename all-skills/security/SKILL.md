---
name: security
description: Implementa segurança em código (web, desktop, API). Use para proteger dados de clientes/alunos Somma, LGPD compliance Instituto Bruna, credenciais de parceiros, ou dados sensíveis ecosys AUTO. Cobre autenticação (JWT, OAuth), autorização, criptografia, HTTPS, CORS, SQL injection, XSS, rate limiting — tudo pronto produção.
---

# Security — Código Seguro para Web e Desktop

## O que faz

Implementa segurança desde o início:

- **Autenticação** — login seguro, JWT/OAuth, MFA
- **Autorização** — quem pode acessar o quê
- **Criptografia** — dados sensíveis encrypted at rest & in transit
- **LGPD/Privacy** — consentimento, retenção de dados
- **API Security** — rate limiting, CORS, input validation
- **Infrastructure** — firewall, secrets management, audit logs

## Por que importa pra você

**Somma**: Dados de 3.3K alunos (email, pagamento, andamento treino)  
**Instituto Bruna**: Dados sensíveis de saúde (regulado por LGPD)  
**ecosys AUTO**: Dados de oficinas, transações financeiras

Se vazar = perda de confiança, multa LGPD, problema legal.

## Segurança por camada

### 1. **Autenticação (user login)**

**Opção A: Local (email + password)**
```javascript
// ❌ Inseguro (nunca faça!)
app.post('/login', async (req, res) => {
  const user = await db.query('SELECT * FROM users WHERE email = ?', [req.body.email]);
  if (user.password === req.body.password) { // plaintext! 🚨
    res.json({ token: user.id }); // não é token seguro!
  }
});

// ✅ Seguro
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

app.post('/login', async (req, res) => {
  const user = await db.query('SELECT * FROM users WHERE email = ?', [req.body.email]);
  const passwordValid = await bcrypt.compare(req.body.password, user.passwordHash);
  
  if (passwordValid) {
    const token = jwt.sign({ userId: user.id }, SECRET_KEY, { expiresIn: '7d' });
    res.cookie('token', token, { httpOnly: true, secure: true, sameSite: 'strict' });
    res.json({ success: true });
  }
});
```

**Opção B: OAuth (Google, GitHub)**
```javascript
// Use OAuth (Google) — Somma/Instituto pode implementar
// Terceira cobram fazer login, você não guarda password
const passport = require('passport');

app.get('/auth/google', passport.authenticate('google'));
app.get('/auth/google/callback', passport.authenticate('google', { 
  successRedirect: '/dashboard', 
  failureRedirect: '/login' 
}));
```

**Dica**: OAuth é mais seguro (você não guarda passwords), use pra public apps.

### 2. **Autorização (quem pode fazer o quê)**

**Problema**: Aluno consegue ver dados de outro aluno
```javascript
// ❌ Inseguro (sem verificação)
app.get('/student/:id', async (req, res) => {
  const student = await db.query('SELECT * FROM students WHERE id = ?', [req.params.id]);
  res.json(student); // qualquer um vê!
});

// ✅ Seguro (verifica permissão)
app.get('/student/:id', authMiddleware, async (req, res) => {
  const student = await db.query('SELECT * FROM students WHERE id = ?', [req.params.id]);
  
  // Verifica: o token é do próprio aluno ou é admin?
  if (req.user.id !== student.id && req.user.role !== 'admin') {
    return res.status(403).json({ error: 'Forbidden' });
  }
  
  res.json(student);
});
```

**Padrão RBAC** (Role-Based Access Control):
```
user.role = 'student' → vê apenas seu próprio perfil
user.role = 'coach' → vê alunos que treina
user.role = 'admin' → vê tudo
```

### 3. **Criptografia (dados em repouso)**

**Dados sensíveis que precisam criptografar**:
```
- Passwords (hash com bcrypt)
- CPF/RG (encrypt com chave)
- Histórico médico (encrypt)
- Contrato confidencial (encrypt)
- Números de cartão de crédito (não guarde!)
```

```javascript
// Criptografo arquivo
const crypto = require('crypto');
const ENCRYPTION_KEY = process.env.ENCRYPTION_KEY; // 32 bytes

function encrypt(text) {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv('aes-256-cbc', Buffer.from(ENCRYPTION_KEY), iv);
  let encrypted = cipher.update(text);
  encrypted = Buffer.concat([encrypted, cipher.final()]);
  return iv.toString('hex') + ':' + encrypted.toString('hex');
}

function decrypt(text) {
  const [iv, encrypted] = text.split(':');
  const decipher = crypto.createDecipheriv('aes-256-cbc', Buffer.from(ENCRYPTION_KEY), Buffer.from(iv, 'hex'));
  let decrypted = decipher.update(Buffer.from(encrypted, 'hex'));
  decrypted = Buffer.concat([decrypted, decipher.final()]);
  return decrypted.toString();
}

// Uso
const cpfEncrypted = encrypt('123.456.789-00');
await db.saveStudent({ cpf: cpfEncrypted });
const cpfDecrypted = decrypt(cpfEncrypted); // só quando precisa
```

### 4. **LGPD (Lei Geral de Proteção de Dados)**

**Você precisa** (Instituto Bruna especialmente):
```
✅ Consentimento explícito pra coletar dados
✅ Privacidade policy atualizada
✅ Direito de acesso (usuário vê seus dados)
✅ Direito de deletar (usuário deleta sua conta)
✅ Data retention policy (não guarda forever)
✅ Breach notification (se vazar, avisa em 72h)
```

**Implementação checklist**:
```javascript
// 1. Consentimento ao signup
app.post('/signup', async (req, res) => {
  if (!req.body.acceptTerms) {
    return res.status(400).json({ error: 'Deve aceitar termos' });
  }
  // ... criar usuario
});

// 2. Direito de acesso (usuário baixa seus dados)
app.get('/my-data', authMiddleware, async (req, res) => {
  const data = await db.query('SELECT * FROM users WHERE id = ?', [req.user.id]);
  res.json(data);
});

// 3. Direito de deletar
app.delete('/my-account', authMiddleware, async (req, res) => {
  await db.query('DELETE FROM users WHERE id = ?', [req.user.id]);
  // Também deleta dados relacionados (alunos, agendamentos)
  res.json({ success: true });
});

// 4. Data retention
app.get('/cleanup-old-data', async (req, res) => {
  // Delete registros > 2 anos
  const twoYearsAgo = new Date(Date.now() - 2*365*24*60*60*1000);
  await db.query('DELETE FROM logs WHERE createdAt < ?', [twoYearsAgo]);
});
```

### 5. **API Security**

**Rate limiting** (previne brute force):
```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100 // máx 100 requests por IP
});

app.post('/login', limiter, async (req, res) => { ... });
app.post('/signup', limiter, async (req, res) => { ... });
```

**Input validation** (SQL injection, XSS):
```javascript
// ❌ Vulnerável
app.get('/search', async (req, res) => {
  const results = await db.query(`SELECT * FROM products WHERE name LIKE '%${req.query.q}%'`);
  res.json(results);
});

// ✅ Seguro (parametrized query)
app.get('/search', async (req, res) => {
  const results = await db.query('SELECT * FROM products WHERE name ILIKE ?', [`%${req.query.q}%`]);
  res.json(results);
});
```

**CORS** (controla quem pode acessar sua API):
```javascript
const cors = require('cors');

app.use(cors({
  origin: ['https://somma.com.br', 'https://app.somma.com.br'], // só essas origins
  credentials: true
}));
```

### 6. **Infrastructure Security**

**HTTPS obrigatório**:
```
- Compre certificado SSL (Let's Encrypt = grátis)
- Redirect HTTP → HTTPS
- HSTS header (força HTTPS permanente)
```

**Environment variables** (secrets):
```bash
# ❌ Não faça
const DB_PASS = 'senha123'; // no código!

# ✅ Faça
# .env
DATABASE_PASSWORD=senha123
ENCRYPTION_KEY=xxx
OAUTH_CLIENT_SECRET=xxx

// no código
const dbPass = process.env.DATABASE_PASSWORD;
```

**Firewall & rate limiting no server**:
```
- CloudFlare: DDoS protection, WAF
- Nginx: reverse proxy, rate limiting
- AWS Security Groups: whitelist IPs
```

## Checklist de segurança (por release)

- [ ] **Autenticação**:
  - [ ] Password hashed com bcrypt
  - [ ] JWT com expiração
  - [ ] Cookies httpOnly
  - [ ] MFA ativado (se dados sensíveis)

- [ ] **Autorização**:
  - [ ] Cada endpoint verifica permissão
  - [ ] Testado: aluno não vê dados de outro

- [ ] **Criptografia**:
  - [ ] CPF, email, dados sensíveis encrypted
  - [ ] HTTPS ativado

- [ ] **Input validation**:
  - [ ] Parametrized queries (SQL injection)
  - [ ] Whitelist inputs (XSS)
  - [ ] File upload validado (tipo, size)

- [ ] **Rate limiting**:
  - [ ] Login, signup limitados
  - [ ] API endpoints com rate limits

- [ ] **LGPD**:
  - [ ] Privacidade policy
  - [ ] Consentimento ao signup
  - [ ] Direito de acesso, deletar
  - [ ] Data retention definida

- [ ] **Infrastructure**:
  - [ ] HTTPS/SSL ativo
  - [ ] Secrets em .env (not git)
  - [ ] Backups automáticos
  - [ ] Logs de acesso

## Ferramentas úteis

**Testing**:
- OWASP Top 10 (checklist)
- Burp Suite (penetration testing)
- SonarQube (code quality, security)

**Monitoring**:
- Sentry (error tracking, includes security)
- Datadog (infrastructure + security)

**Libraries**:
- bcrypt (password hashing)
- jsonwebtoken (JWT)
- dotenv (environment variables)
- helmet (secure headers)
- express-rate-limit (rate limiting)

## Dicas críticas

⚠️ **Nunca** guarde passwords em plaintext  
⚠️ **Nunca** coloque secrets no git  
⚠️ **Sempre** use parametrized queries  
⚠️ **Sempre** valide input do usuário  
⚠️ **Sempre** use HTTPS em produção  
⚠️ **Nunca** confie em client-side validation (faça no servidor)

## Próximos passos

1. **Audit segurança atual** — qual é o maior risco?
2. **Implemente autenticação segura** (bcrypt + JWT)
3. **Adicione autorização** (role-based)
4. **Valide inputs** (parameterized queries)
5. **LGPD compliance** (privacidade, consentimento, deletar)
6. **Monitor** (logs, alertas)

Pro Instituto Bruna: LGPD é **crítico** — feliz ajudar compliance!
