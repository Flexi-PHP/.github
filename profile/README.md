# Welcome to Flexi-PHP 🚀

<div align="center">

**The Flexible Framework that Respects Standards**

*Building scalable, maintainable PHP applications with modular architecture and PSR compliance*

[![GitHub Organization](https://img.shields.io/badge/GitHub-Flexi--PHP-181717?style=for-the-badge&logo=github)](https://github.com/Flexi-PHP)
[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![PSR Standards](https://img.shields.io/badge/PSR-Compliant-4F5D95?style=for-the-badge)](https://www.php-fig.org/psr/)

</div>

---

## 🎯 About Flexi Framework

Flexi is a modern, modular PHP framework designed with flexibility and standards compliance at its core. We believe in building software that is:

- **🔧 Modular by Design** - Each component is self-contained and independently maintainable
- **📐 Standards-First** - Full PSR compliance ensures interoperability and future-proofing
- **⚡ Performance-Focused** - Load only what you need, when you need it
- **🎨 Developer-Friendly** - Clean architecture patterns that make sense
- **🔒 Enterprise-Ready** - Battle-tested patterns for scalable applications

### Our Philosophy

We respect PHP standards and embrace modern development practices. Flexi provides a solid foundation through contracts-driven development, event-driven architecture (CQRS), and dependency injection - all while maintaining the flexibility to adapt to your specific needs.

---

## 🏗️ Architecture Highlights

### Contracts-Driven Development
All modules depend on central contracts (interfaces), not concrete implementations. This ensures loose coupling, high cohesion, and maximum flexibility.

### PSR Standards Compliance
- **PSR-3** - Logging interfaces
- **PSR-7/15** - HTTP Message & Server Middleware
- **PSR-11** - Container interfaces
- **PSR-14** - Event Dispatcher
- **PSR-16** - Caching interfaces

### Event-Driven & CQRS
Separation of reads and writes through Command Query Responsibility Segregation, making your applications easier to scale and maintain.

---

## 📦 Core Repositories

### [flexi-core](https://github.com/Flexi-PHP/flexi-core)
The heart of the framework - providing the foundation for building scalable, standards-compliant PHP applications with modular architecture.

### [flexi-contracts](https://github.com/Flexi-PHP/flexi-contracts)
Central package containing all interfaces, base classes, value objects, and utility traits that define the framework's contracts.

---

## 🧩 Module Ecosystem

Flexi's power comes from its rich ecosystem of specialized modules:

### Authentication & Security
- **[flexi-module-auth](https://github.com/Flexi-PHP/flexi-module-auth)** - Robust authentication and authorization

### Performance & Optimization
- **[flexi-module-cache](https://github.com/Flexi-PHP/flexi-module-cache)** - PSR-16 compliant caching mechanisms
- **[flexi-module-session](https://github.com/Flexi-PHP/flexi-module-session)** - Advanced session management

### Observability & Monitoring
- **[flexi-module-logging](https://github.com/Flexi-PHP/flexi-module-logging)** - PSR-3 logging with multiple backends
- **[flexi-module-healthcheck](https://github.com/Flexi-PHP/flexi-module-healthcheck)** - Health check endpoints for monitoring

### Developer Experience
- **[flexi-module-devtools](https://github.com/Flexi-PHP/flexi-module-devtools)** - Development and debugging tools
- **[flexi-module-404](https://github.com/Flexi-PHP/flexi-module-404)** - Elegant error page handling

### Integration & Workflows
- **[flexi-module-webhooks](https://github.com/Flexi-PHP/flexi-module-webhooks)** - Event-driven webhook integrations

---

## 🚀 Getting Started

```bash
# Create a new project
composer create-project flexi/core myapp

# Or explore individual modules
composer require flexi/module-auth
composer require flexi/module-cache
```

### Quick Example

```php
<?php
// public/index.php
require_once __DIR__ . '/../vendor/autoload.php';

use Flexi\Infrastructure\Ui\Web\Application;
use Flexi\Infrastructure\Factories\ContainerFactory;

// Bootstrap the application with the DI container
$container = ContainerFactory::getInstance();
$app = new Application($container);

// Run the application - routes are configured via JSON
$app->run();
```

Create a custom module under `modules` directory as `modules/MyModule` and place routes in `MyModule/Config/routes.json`:

```json
{
  "routes": [
    {
      "name": "hello",
      "path": "/hello",
      "method": "GET",
      "controller": "Flexi\\Modules\\MyModule\\Controllers\\HelloController"
    }
  ]
}
```

---

## 🌟 Why Choose Flexi?

| Feature | Benefit |
|---------|---------|
| **Modular Architecture** | Add or remove functionality without affecting the core |
| **PSR Standards** | Seamless integration with any PSR-compliant library |
| **Dependency Injection** | Built-in container for better testability |
| **Event-Driven** | Decouple components with a powerful event system |
| **Flexible Routing** | Support for web, API, and CLI endpoints |
| **Lightweight** | Load only what you need - no bloat |

---

## 📚 Resources

- **Documentation** - [View on GitHub](https://github.com/Flexi-PHP/flexi-core/tree/main/docs)
- **Packagist** - [flexi/contracts](https://packagist.org/packages/flexi/contracts)
- **Community** - [Discussions](https://github.com/orgs/Flexi-PHP/discussions)
- **Examples** - Check out individual module repositories for implementation examples

---

## 🤝 Contributing

We welcome contributions from the community! Whether it's:

- 🐛 Bug reports and fixes
- ✨ New feature proposals
- 📖 Documentation improvements
- 💡 Module ideas and implementations

Check out our repositories and feel free to open issues or submit pull requests.

---

## 🛡️ Standards & Quality

Flexi-PHP is committed to:
- ✅ Full PHP-FIG PSR compliance
- ✅ Comprehensive testing
- ✅ Clean, maintainable code
- ✅ Security best practices
- ✅ Semantic versioning

---

## 📬 Connect With Us

Have questions or want to discuss Flexi? 

- Browse our [repositories](https://github.com/orgs/Flexi-PHP/repositories)
- Join the [discussions](https://github.com/orgs/Flexi-PHP/discussions)
- Check out our modules on [Packagist](https://packagist.org/packages/flexi/)

---

<div align="center">

**Build flexible. Build with standards. Build with Flexi.**

Made with ❤️ by the Flexi-PHP community

</div>
