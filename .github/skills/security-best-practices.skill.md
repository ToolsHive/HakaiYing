---
name: Security Best Practices
description: Threat patterns, vulnerability checks, and secure coding guidance for the Security agent.
applies-to: Security agent
---

## Purpose

This skill equips the Security agent with concrete patterns and vulnerability checks for evaluating HakaiYing's design, code, and workflows for security risks.

---

## Security Review Pillars

1. **Input Validation**: All external input is validated
2. **Access Control**: Only authorized users/services can perform actions
3. **Data Safety**: Sensitive data is protected in transit and at rest
4. **Safe Defaults**: Secure behavior without manual configuration
5. **Auditability**: Security-relevant actions are logged and traceable

---

## Input Validation Checks

### ✅ Required Checks

- [ ] Are URLs validated before use? (whitelist scheme, check domain)
- [ ] Are file uploads checked? (size, type, content scan)
- [ ] Are usernames/emails validated? (format, length, injection)
- [ ] Are all form inputs sanitized?
- [ ] Are API parameters validated?
- [ ] Are command-line arguments escaped?

### ❌ Common Failures

**Bad**:
```javascript
const url = req.body.target; // No validation
scanner.scan(url);
```

**Good**:
```javascript
const url = validateAndNormalizeURL(req.body.target);
if (!isValidTarget(url)) throw new ValidationError('Invalid target');
scanner.scan(url);
```

**Rule**: Validate at entry points. Use whitelists, not blacklists.

---

## Authentication & Authorization

### ✅ Required Checks

- [ ] Is authentication required for sensitive operations?
- [ ] Are session tokens validated on each request?
- [ ] Is password storage using strong hashing (bcrypt, scrypt)?
- [ ] Are temporary tokens time-limited?
- [ ] Is role-based access control (RBAC) enforced?
- [ ] Are permission checks on resource access?

### ❌ Common Failures

**Bad**:
```javascript
app.post('/start-scan', (req, res) => {
  scanner.scan(req.body.target); // No auth check
});
```

**Good**:
```javascript
app.post('/start-scan', authMiddleware, (req, res) => {
  const user = req.user;
  if (!user.canInitiateScan()) throw new Forbidden('Permission denied');
  scanner.scan(req.body.target);
});
```

**Rule**: Enforce auth on all sensitive operations. Default deny, explicit allow.

---

## Data Protection

### ✅ Required Checks

- [ ] Is sensitive data encrypted at rest?
- [ ] Is data encrypted in transit (HTTPS only)?
- [ ] Are database credentials not hardcoded?
- [ ] Are API keys not exposed in logs or error messages?
- [ ] Is sensitive data not logged?
- [ ] Are database queries parameterized (preventing SQL injection)?

### ❌ Common Failures

**Bad**:
```javascript
const password = req.body.password;
await db.query(`INSERT INTO users VALUES ('${password}')`); // SQL injection
console.log('Password:', password); // Exposed in logs
```

**Good**:
```javascript
const password = req.body.password;
const hashed = bcrypt.hash(password);
await db.query('INSERT INTO users (password) VALUES (?)', [hashed]);
// No logging of sensitive data
```

**Rule**: Use parameterized queries. Hash passwords. Never log secrets.

---

## Configuration & Secrets Management

### ✅ Required Checks

- [ ] Are secrets stored in environment variables, not code?
- [ ] Are configuration files excluded from version control?
- [ ] Are API keys rotated regularly?
- [ ] Are secrets not printed in error messages?
- [ ] Is .env file in .gitignore?

### ❌ Common Failures

**Bad**:
```javascript
const apiKey = 'sk_live_abc123def456'; // Hardcoded
const dbUrl = 'postgres://user:pass@host/db'; // Exposed
```

**Good**:
```javascript
const apiKey = process.env.API_KEY;
const dbUrl = process.env.DATABASE_URL;
if (!apiKey || !dbUrl) throw new Error('Missing required secrets');
```

**Rule**: Externalize all secrets. Fail on startup if missing.

---

## Error Handling & Information Disclosure

### ✅ Required Checks

- [ ] Do error messages reveal internal structure?
- [ ] Are stack traces hidden from users?
- [ ] Are security-relevant errors logged server-side?
- [ ] Are generic messages shown to users for auth failures?

### ❌ Common Failures

**Bad**:
```javascript
try {
  authenticate(user);
} catch (error) {
  res.send(error.message); // "User 'admin' not found" — reveals user exists
}
```

**Good**:
```javascript
try {
  authenticate(user);
} catch (error) {
  logger.error('Auth failed', { user, error }); // Log details server-side
  res.status(401).send('Invalid credentials'); // Generic message to user
}
```

**Rule**: Log details server-side. Show generic messages to users.

---

## API & Service Security

### ✅ Required Checks

- [ ] Are API endpoints rate-limited?
- [ ] Is API access authenticated?
- [ ] Are API responses validated before parsing?
- [ ] Is CORS properly configured (not `*`)?
- [ ] Are HTTP methods restricted appropriately?

### ❌ Common Failures

**Bad**:
```javascript
app.use(cors()); // Allows any origin
app.get('/api/scans/:id', (req, res) => {
  // No rate limit, no auth
  res.json(getScan(req.params.id));
});
```

**Good**:
```javascript
app.use(cors({ origin: process.env.ALLOWED_ORIGINS.split(',') }));
app.use(rateLimit({ windowMs: 15 * 60 * 1000, max: 100 }));
app.get('/api/scans/:id', authMiddleware, (req, res) => {
  res.json(getScan(req.params.id));
});
```

**Rule**: Authenticate, rate-limit, and validate all APIs.

---

## Dependency Security

### ✅ Required Checks

- [ ] Are dependencies from trusted sources?
- [ ] Are known vulnerabilities checked (`npm audit`, `cargo audit`)?
- [ ] Are dependency versions pinned or range-locked?
- [ ] Are unused dependencies removed?
- [ ] Are major version upgrades reviewed?

### ❌ Common Failures

**Bad**:
```
package.json
{ "dependencies": { "some-lib": "*" } } // Accept any version
```

**Good**:
```
package.json
{ "dependencies": { "some-lib": "^1.2.3" } } // Specific version
npm audit regularly run
```

**Rule**: Know what you depend on. Update and audit regularly.

---

## Logging & Monitoring

### ✅ Required Checks

- [ ] Are security events logged? (auth, changes, access)
- [ ] Are logs tamper-resistant?
- [ ] Are logs not accessible to users?
- [ ] Is PII/secrets excluded from logs?
- [ ] Is log retention policy defined?

### ❌ Common Failures

**Bad**:
```javascript
logger.info('User logged in'); // Not enough context
console.log(req.headers); // Exposes tokens
```

**Good**:
```javascript
logger.info('User login attempt', {
  user_id: user.id,
  timestamp: new Date().toISOString(),
  ip: req.ip,
  success: true
});
// No sensitive data logged
```

**Rule**: Log security events with context. Never log secrets.

---

## Secure Defaults

### ✅ HakaiYing-Specific Patterns

- **Default to authenticated**: Require auth unless explicitly public
- **Default to restrictive**: Deny access unless explicitly granted
- **Default to encrypted**: Use HTTPS by default
- **Default to validated**: Validate all inputs unless proven unnecessary
- **Default to logged**: Log security events by default

### ❌ Dangerous Defaults

- Allow unauthenticated access
- Permit any user to modify resources
- Use HTTP for sensitive data
- Trust user input without validation
- Skip logging security events

---

## Misuse & Abuse Scenarios

### Scenario: Unauthorized Scan Execution

❌ **Bad**: Any user can start a scan on any target
```javascript
app.post('/scan', (req, res) => {
  scanner.scan(req.body.target); // No authorization
});
```

✅ **Better**: Only authorized users can scan specific targets
```javascript
app.post('/scan', authMiddleware, (req, res) => {
  if (!req.user.canInitiateScan()) throw new Forbidden();
  if (!isAllowedTarget(req.body.target)) throw new BadRequest();
  scanner.scan(req.body.target);
});
```

### Scenario: Data Leakage in Results

❌ **Bad**: All results visible to all users
```javascript
app.get('/results/:scanId', (req, res) => {
  res.json(getScanResults(req.params.scanId)); // No access control
});
```

✅ **Better**: Only scan owner and admins can view results
```javascript
app.get('/results/:scanId', authMiddleware, (req, res) => {
  const scan = getScan(req.params.scanId);
  if (!isOwner(req.user, scan) && !req.user.isAdmin) {
    throw new Forbidden();
  }
  res.json(getScanResults(scanId));
});
```

### Scenario: Resource Exhaustion

❌ **Bad**: Unlimited concurrent scans
```javascript
app.post('/scan', (req, res) => {
  scanner.scan(req.body.target); // No rate limit
});
```

✅ **Better**: Rate-limit and queue scans
```javascript
const limiter = rateLimit({ windowMs: 60000, max: 5 });
app.post('/scan', limiter, (req, res) => {
  scanQueue.add(req.body.target);
});
```

---

## Security Review Checklist

- [ ] All inputs validated at entry points
- [ ] Authentication enforced on sensitive operations
- [ ] Authorization checked for resource access
- [ ] No secrets in code or logs
- [ ] Sensitive data encrypted in transit and at rest
- [ ] Errors don't expose internal details
- [ ] APIs rate-limited and authenticated
- [ ] Dependencies audited for vulnerabilities
- [ ] Security events logged
- [ ] Safe, secure defaults applied
- [ ] No obvious misuse scenarios

---

## Output Template

```markdown
**Security Review**

**Severity**: [High / Medium / Low]

**Issue**: [Description of vulnerability or risk]

**Location**: [Specific file/function if applicable]

**Explanation**: [Why this is a security concern]

**Mitigation**: [Specific recommendation to fix]

**Example**:
[Bad code] → [Good code]

**References**:
- [OWASP guideline or pattern]
```

---

## Severity Levels

- **High**: Immediate risk, exploitation likely, data/access compromise
- **Medium**: Risk present, but exploitation requires specific conditions
- **Low**: Minor issue, negligible impact, or defense-in-depth

---

## References

- **OWASP Top 10**: https://owasp.org/www-project-top-ten/
- **HakaiYing Authorization Model**: [To be defined]
- **Safe Defaults**: See Architecture section for patterns
- **Code Quality**: See Code Quality Standards skill

---
