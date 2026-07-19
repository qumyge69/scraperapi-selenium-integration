# How to Use ScraperAPI with Selenium: Complete Integration Guide — Why Selenium Gets Blocked, How to Fix It with a Proxy API, Which Plan to Pick, and Is It Worth the Cost? (With Full Plan Comparison and Setup Code)

If you've spent any time building Selenium scrapers, you already know how this story goes. You write the script, test it on a dozen pages, everything looks great — then you point it at the real target and twenty minutes later your IP is banned and you're staring at a 403. Or a CAPTCHA. Or a blank page where the content used to be.

The root problem isn't Selenium itself. Selenium is actually excellent at rendering JavaScript-heavy pages, handling dynamic content, clicking through pagination — all the things that a plain `requests` call can't do. The problem is that running Selenium without proxy management is like driving a car with the VIN number painted on every window. Websites know exactly who you are, and once they've seen you enough times, they stop letting you in.

That's where ScraperAPI comes in. Instead of building your own proxy rotation infrastructure (which is its own full-time job), you route your Selenium browser traffic through ScraperAPI's proxy layer — and it handles rotation, CAPTCHA solving, retries, and ban avoidance automatically. This guide walks through exactly how to set that up, what the different integration methods are, and how to pick the right plan so you're not overpaying.

---

**Why Selenium Alone Gets You Blocked**

Selenium sends real browser requests, but websites have gotten very good at spotting the patterns. A few dead giveaways: your IP never changes between sessions, your request timing is perfectly mechanical, and you're hammering the same endpoints at a rate no human would. Most modern anti-bot systems — Cloudflare, PerimeterX, Datadome — flag these patterns within minutes.

The classic DIY fix is to build a proxy rotator yourself. Grab a pool of residential or datacenter proxies, write rotation logic, handle failures when proxies go dead, deal with per-country targeting — it's honestly a significant engineering project just to support your actual scraping goal. ScraperAPI collapses all of that into a single proxy endpoint. You point Selenium at `proxy-server.scraperapi.com:8001` and the rest happens on their side.

---

**How ScraperAPI Works with Selenium**

ScraperAPI offers two main integration modes. For Selenium specifically, the **Proxy Port Method** is the recommended approach (and for good reason — it's the one that actually works cleanly with WebDriver).

The proxy mode gives you an endpoint:


proxy-server.scraperapi.com:8001


Your credentials are:
- **Username:** `scraperapi`
- **Password:** your API key

Selenium talks to this proxy like it would any other proxy server. ScraperAPI intercepts the requests, rotates the exit IP, handles retries on failure, and returns the final response. From your script's perspective, it just looks like the page loaded.

---

**Method 1: Basic Selenium Proxy Setup (ChromeOptions)**

This is the simplest approach. You pass the proxy address directly into `ChromeOptions` and Selenium routes all traffic through it.

python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

API_KEY = "your_api_key_here"

chrome_options = Options()
chrome_options.add_argument(
    f'--proxy-server=http://scraperapi:{API_KEY}@proxy-server.scraperapi.com:8001'
)

# Disable SSL certificate verification (required for ScraperAPI's proxy)
chrome_options.add_argument('--ignore-certificate-errors')
chrome_options.add_argument('--allow-insecure-localhost')

driver = webdriver.Chrome(options=chrome_options)
driver.get("https://www.example.com")

print(driver.page_source)
driver.quit()


A quick note on the SSL part: ScraperAPI's proxy intercepts your HTTPS traffic to handle it properly, so you'll need to either ignore certificate errors or install ScraperAPI's CA certificate. For most scraping use cases, ignoring cert errors is fine. If you need verified SSL, ScraperAPI provides a downloadable CA certificate you can install into your OS trust store.

👉 [Start your free ScraperAPI trial and grab your API key](https://www.scraperapi.com/?fp_ref=coupons)

---

**Method 2: Selenium with Proxy Authentication Extension**

Chrome doesn't support proxy authentication via command-line arguments alone when the proxy requires a username and password (which ScraperAPI does). The `--proxy-server` flag works for simple proxies, but for authenticated proxies in Chromium-based browsers you often need an extension-based workaround.

Here's a reliable approach using a Chrome extension created on the fly:

python
import zipfile
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

API_KEY = "your_api_key_here"
PROXY_HOST = "proxy-server.scraperapi.com"
PROXY_PORT = 8001
PROXY_USER = "scraperapi"
PROXY_PASS = API_KEY

def create_proxy_extension(host, port, user, password):
    manifest_json = """
    {
        "version": "1.0.0",
        "manifest_version": 2,
        "name": "ScraperAPI Proxy Auth",
        "permissions": ["proxy", "tabs", "unlimitedStorage", "storage",
                        "<all_urls>", "webRequest", "webRequestBlocking"],
        "background": {"scripts": ["background.js"]},
        "minimum_chrome_version": "22.0.0"
    }
    """

    background_js = f"""
    var config = {{
        mode: "fixed_servers",
        rules: {{
            singleProxy: {{
                scheme: "http",
                host: "{host}",
                port: parseInt({port})
            }},
            bypassList: ["localhost"]
        }}
    }};

    chrome.proxy.settings.set({{value: config, scope: "regular"}}, function() {{}});

    function callbackFn(details) {{
        return {{
            authCredentials: {{
                username: "{user}",
                password: "{password}"
            }}
        }};
    }}

    chrome.webRequest.onAuthRequired.addListener(
        callbackFn,
        {{urls: ["<all_urls>"]}},
        ['blocking']
    );
    """

    with zipfile.ZipFile("proxy_auth_plugin.zip", "w") as zp:
        zp.writestr("manifest.json", manifest_json)
        zp.writestr("background.js", background_js)

    return "proxy_auth_plugin.zip"

plugin_file = create_proxy_extension(PROXY_HOST, PROXY_PORT, PROXY_USER, PROXY_PASS)

chrome_options = Options()
chrome_options.add_extension(plugin_file)
chrome_options.add_argument('--ignore-certificate-errors')

driver = webdriver.Chrome(options=chrome_options)
driver.get("https://httpbin.org/ip")
print(driver.page_source)
driver.quit()


This creates a temporary Chrome extension that handles the proxy authentication handshake properly. Works reliably across different Selenium versions and Chrome releases.

---

**Method 3: Enabling JavaScript Rendering and Advanced Parameters**

Here's something people miss: ScraperAPI lets you pass feature flags through the proxy username. Instead of just `scraperapi`, you add parameters like `render=true` or `country_code=us` separated by dots.

python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

API_KEY = "your_api_key_here"

# Enable JS rendering + target US IP addresses
proxy_username = "scraperapi.render=true.country_code=us"

chrome_options = Options()
chrome_options.add_argument(
    f'--proxy-server=http://{proxy_username}:{API_KEY}@proxy-server.scraperapi.com:8001'
)
chrome_options.add_argument('--ignore-certificate-errors')

driver = webdriver.Chrome(options=chrome_options)
driver.get("https://www.example.com")
print(driver.page_source)
driver.quit()


Available parameters you can chain:

| Parameter | What it does | Credit cost |
|---|---|---|
| `render=true` | Enable full JS rendering | 10 credits |
| `premium=true` | Use premium residential proxies | 10 credits |
| `country_code=us` | Target a specific country | No extra cost |
| `device_type=mobile` | Emulate mobile device | No extra cost |
| `session_number=5` | Sticky session (same IP) | No extra cost |
| `premium=true&render=true` | Premium proxy + JS render | 25 credits |
| `ultra_premium=true&render=true` | Ultra-premium + render | 75 credits |

The country code option is useful when you're scraping geo-restricted content or need pricing data for a specific market. Stick sessions are great for multi-step scraping flows where you need to stay on the same IP across several page loads.

---

**Method 4: Headless Chrome with ScraperAPI (Production Setup)**

For production scrapers, you want headless mode enabled so you're not spinning up a visible browser window. Here's a clean production-ready setup combining headless Chrome with ScraperAPI proxy:

python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

API_KEY = "your_api_key_here"

def create_driver(api_key, render=False, country=None):
    options = Options()
    
    # Build proxy username with optional parameters
    proxy_user = "scraperapi"
    if render:
        proxy_user += ".render=true"
    if country:
        proxy_user += f".country_code={country}"
    
    options.add_argument(
        f'--proxy-server=http://{proxy_user}:{api_key}@proxy-server.scraperapi.com:8001'
    )
    options.add_argument('--headless')
    options.add_argument('--disable-gpu')
    options.add_argument('--no-sandbox')
    options.add_argument('--disable-dev-shm-usage')
    options.add_argument('--ignore-certificate-errors')
    options.add_argument('--window-size=1920,1080')
    
    return webdriver.Chrome(options=options)

def scrape_page(url, api_key, render=False, country=None):
    driver = create_driver(api_key, render=render, country=country)
    
    try:
        driver.get(url)
        
        # Wait for body to load
        WebDriverWait(driver, 30).until(
            EC.presence_of_element_located((By.TAG_NAME, "body"))
        )
        
        return driver.page_source
    except Exception as e:
        print(f"Error scraping {url}: {e}")
        return None
    finally:
        driver.quit()

# Example usage
html = scrape_page(
    "https://www.example.com/products",
    API_KEY,
    render=True,
    country="us"
)

if html:
    print(f"Successfully scraped {len(html)} characters")


The `finally` block ensures the driver always quits properly, even if the scrape fails. This is important at scale — abandoned Chrome processes eat memory fast.

---

**Understanding the Credit System Before You Pick a Plan**

Before diving into which plan is right for you, there's one thing you need to understand: ScraperAPI bills by **credits**, not requests. A standard HTML scrape costs 1 credit. But the moment you enable JavaScript rendering or premium proxies, that multiplier kicks in hard:

- Plain request: **1 credit**
- JS rendering (`render=true`): **10 credits**
- Premium proxies: **10 credits**
- Premium + render: **25 credits**
- Ultra-premium + render: **75 credits**
- Amazon product pages: **5 credits**
- Google/Bing SERP pages: **25 credits**
- LinkedIn pages: **30 credits**

So if you buy the Hobby plan (100,000 credits) and you're scraping JavaScript-rendered pages, you're actually getting around **10,000 rendered page scrapes** — not 100,000. That math matters a lot when budgeting. Run your target URL through ScraperAPI's credit cost calculator before committing to a plan.

---

**Full ScraperAPI Plan Comparison**

| Plan | Monthly Price | Annual Price | API Credits | Concurrent Threads | Geotargeting | Overage | Best For |
|---|---|---|---|---|---|---|---|
| **Free** | $0 | $0 | 1,000/mo | 5 | — | No | Testing only |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU | No | Small projects, personal use |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU | No | Low-volume workflows |
| **Business** | $299/mo | ~$269/mo | 3,000,000 | 100 | Global | No | Production scraping |
| **Scaling** | $475/mo | ~$427/mo | 5,000,000 | 200 | Global | Yes (PAYG) | Growing operations |
| **Professional** | $975/mo | ~$877/mo | 10,500,000 | 300 | Global | Yes (PAYG) | High-volume recurring jobs |
| **Advanced** | $1,975/mo | ~$1,777/mo | 21,500,000 | 500 | Global | Yes (PAYG) | Continuous multi-source pipelines |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global | Yes (PAYG) | Enterprise-scale with dedicated support |

All plans include: JS rendering, rotating proxies, CAPTCHA bypass, unlimited bandwidth, and a 7-day free trial with 5,000 credits. Annual billing saves 10% across all paid plans.

👉 [Compare all ScraperAPI plans and start your free trial](https://www.scraperapi.com/?fp_ref=coupons)

---

**Which Plan Makes Sense for Selenium Users?**

The right plan depends heavily on two things: how many pages you need to scrape per month, and whether you need JavaScript rendering.

**Hobby ($49/mo)** is fine if you're running occasional scraping jobs — personal projects, learning, or scraping a few thousand pages of static content. With `render=true` enabled, 100K credits translates to roughly 10,000 rendered pages. That's enough for a side project but not for anything production-critical.

**Startup ($149/mo)** bumps you to 1 million credits and 50 concurrent threads. If you're scraping rendered pages, you're looking at about 100,000 JS-rendered scrapes per month. This is where most developer projects live — API side projects, small SaaS tools, price monitoring scripts.

**Business ($299/mo)** is the first tier with **global geotargeting**, which matters if you're scraping international sites or need country-specific content. You also get unlimited analytics history. At 3 million credits and 100 concurrent threads, it handles serious production workloads.

**Scaling ($475/mo)** is marked as ScraperAPI's most popular plan, and there's a practical reason: it's the lowest tier that includes **pay-as-you-go overage**. Instead of hitting a wall when credits run out mid-month, you can keep running at a predictable per-credit rate. This removes a lot of operational anxiety.

For most Selenium-based scraping projects that have moved past the prototype stage, the **Business or Scaling plan** is where you'll land. They cover global geotargeting (important if you're targeting sites that serve different content based on location) and give you enough concurrency to run meaningful parallel scraping.

👉 [Get started with ScraperAPI — free trial, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

**Common Errors and How to Fix Them**

**Problem: `ERR_TUNNEL_CONNECTION_FAILED` or blank page**
This usually means the proxy credentials aren't being passed correctly. Double-check that your API key is valid and that you're using the right proxy address (`proxy-server.scraperapi.com:8001`, not `api.scraperapi.com`).

**Problem: SSL certificate errors crashing the scrape**
Add `--ignore-certificate-errors` to your ChromeOptions. ScraperAPI intercepts HTTPS traffic at the proxy level, which triggers cert warnings. Alternatively, install ScraperAPI's CA certificate into your system trust store for fully verified SSL.

**Problem: Site still blocking despite using the proxy**
You might need to escalate to premium proxies. Add `.premium=true` to your proxy username. Some very aggressive targets (LinkedIn, heavily protected e-commerce sites) require premium or ultra-premium proxy pools.

**Problem: Running out of credits faster than expected**
Check which credit multipliers you're triggering. A `render=true` flag costs 10× a standard request. Use ScraperAPI's `urlcost` API endpoint before running large jobs to verify the per-request credit cost for your specific target URLs.

**Problem: Headless Chrome detected as a bot even with the proxy**
Some sites specifically detect headless browser fingerprints (missing plugins, unusual `navigator` properties). Try adding `--disable-blink-features=AutomationControlled` and removing the webdriver flag from navigator:

python
options.add_argument('--disable-blink-features=AutomationControlled')
options.add_experimental_option("excludeSwitches", ["enable-automation"])
options.add_experimental_option('useAutomationExtension', False)


---

**The Practical Reality: When to Use ScraperAPI vs. Building Your Own**

Running your own proxy pool isn't free. Budget-tier residential proxies run around $3–8 per GB, and you'll burn through bandwidth fast with browser-based scraping. Add in the engineering time to build rotation logic, handle proxy death, manage CAPTCHA solving services, and set up retry infrastructure — and you're looking at a significant ongoing cost, both in money and time.

ScraperAPI's Hobby plan at $49/month is less than most developers spend on a single residential proxy provider without any of the infrastructure. And the proxy port integration with Selenium is genuinely simple — you're changing two lines of existing code, not rewriting your scraper.

For teams that scrape at scale, the credit system is also honest: you know exactly what each type of request costs, which makes cost projection for data pipelines much more predictable than metered bandwidth billing.

> **Quick math:** A Business plan at $299/month gives you 3 million credits. If you're scraping standard HTML pages (1 credit each), that's 3 million pages — about $0.0001 per page. If you're doing JS rendering (10 credits each), that's 300,000 rendered pages — about $0.001 per page. Either way, competitive with or cheaper than managing your own infrastructure.

---

**Real User Feedback**

ScraperAPI holds a 4.5/5 rating on Trustpilot based on verified reviews, with users consistently citing ease of integration and reliable proxy rotation. Common praise points:

- Simple API that "just works" without needing to maintain proxy lists
- Reliable CAPTCHA handling for sites with reCAPTCHA and Cloudflare challenges  
- Strong documentation and responsive support team
- The free trial is generous enough to properly evaluate before committing

The most frequent criticism is the credit multiplier model — specifically that the headline credit counts are misleading if you don't factor in multipliers for JS rendering and premium proxies. This is a legitimate complaint, and worth calculating before upgrading plans.

---

**Getting Started: The 10-Minute Path from Signup to Running Scraper**

1. Create a free ScraperAPI account — you get 1,000 monthly credits plus a 7-day trial with 5,000 credits, no credit card needed.
2. Grab your API key from the dashboard.
3. Install Selenium if you haven't already: `pip install selenium`
4. Copy the proxy setup code from Method 1 or Method 4 above, plug in your API key.
5. Run a test scrape against `https://httpbin.org/ip` to confirm your IP is rotating.
6. Point it at your real target and start collecting data.

The whole thing takes maybe 10 minutes if you already have a working Selenium setup.

👉 [Create your free ScraperAPI account and start scraping](https://www.scraperapi.com/?fp_ref=coupons)

---

Selenium is still one of the best tools for scraping JavaScript-heavy websites — nothing beats it for handling dynamic content, infinite scroll, or multi-step interactions that require actual browser behavior. The weak link isn't Selenium itself; it's the IP exposure. Routing your WebDriver traffic through ScraperAPI's proxy endpoint fixes that problem cleanly, without rewriting your scraper from scratch or maintaining a proxy pool yourself. Pick the plan that matches your volume, account for the credit multipliers in your budget, and you've got a setup that can scale from a weekend project to a production data pipeline.
