# SSO Integration Guide for OntoPortal

This guide explains how to integrate a Keycloak/OpenID Connect SSO provider with an OntoPortal instance.

---

## 1. Web UI Configuration

### 1.1 Install the omniauth-keycloak gem

Add to `Gemfile`:

```ruby
gem 'omniauth-keycloak', '~> 1.5.3'
```

### 1.2 Configure OmniAuth Provider

Edit `config/initializers/omniauth.rb`:

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :keycloak_openid,
           'YOUR_CLIENT_ID',           # Client ID from Keycloak
           'YOUR_CLIENT_SECRET',       # Client Secret from Keycloak
           client_options: {
             site: 'https://your-sso-server.com',  # SSO server URL
             realm: 'your-realm',                   # Keycloak realm name
             base_url: ''  # IMPORTANT: Keycloak 17+ removed /auth prefix
           },
           pkce: true,                    # Enable PKCE (required by modern Keycloak)
           scope: 'openid email profile', # Required scopes for userinfo endpoint
           name: 'keycloak'               # Provider name used in routes
end
```

### 1.3 Add Provider to Portal Configuration

Edit `config/bioportal_config_production.rb` (or your environment file):

```ruby
$OAUTH_PROVIDERS = {
  keycloak: {
    enable: true,
    icon: 'your-sso-icon',  # Place in app/assets/images/icons/
    name: 'keycloak',
    strategy: 'keycloak'
  }
}
```

### 1.4 Add SSO Icon

Place your SSO provider's icon (PNG or SVG) in:

```
app/assets/images/icons/your-sso-icon
```

### 1.5 Update Login View (if needed for PNG icons)

In `app/views/login/index.html.haml`, ensure PNG icons are supported:

```haml
- if config[:icon]
  - if config[:icon].end_with?('.svg')
    = inline_svg "icons/#{config[:icon]}", class: 'login-active-sso'
  - else
    = image_tag "icons/#{config[:icon]}", class: 'login-active-sso', width: 40, height: 40
```

---

## 2. API Configuration

### 2.1 Add OAuth Provider to API Config

Edit `config/environments/production.rb` (or appliance.rb):

```ruby
config.oauth_providers = {
  keycloak: {
    check: :access_token,
    link: 'https://your-sso-server.com/realms/your-realm/protocol/openid-connect/userinfo'
  }
}
```

The `link` is the userinfo endpoint that validates access tokens.

---

## 3. ontologies_linked_data Configuration

### 3.1 Add Keycloak Provider Support

In `lib/ontologies_linked_data/models/users/oauth_authentication.rb`:

**Add keycloak to the provider switch (around line 31):**

```ruby
def oauth_authenticate(token, provider)
  user_data = case provider.to_sym
              when :github
                auth_github(token)
              when :google
                auth_google(token)
              when :orcid
                auth_orcid(token)
              when :keycloak  # Add this line
                auth_keycloak(token)
              else
                nil
              end

  create_if_not_exists(user_data) if user_data
end
```

**Add the keycloak authentication method:**

```ruby
def auth_keycloak(token)
  provider_config = Goo.app_config&.dig(:oauth_providers, :keycloak)
  return nil unless provider_config

  response = Faraday.get(provider_config[:link]) do |req|
    req.headers['Authorization'] = "Bearer #{token}"
  end

  return nil unless response.success?

  user_data = JSON.parse(response.body)
  user_from_keycloak_data(user_data)
end

def user_from_keycloak_data(user_data)
  {
    email: user_data['email'],
    username: "#{user_data['given_name']}.#{user_data['family_name']}".downcase.gsub(/\s+/, ''),
    firstName: user_data['given_name'],
    lastName: user_data['family_name']
  }
end
```

**Note:** The username format can be customized. Options:
- `user_data['preferred_username']` - Uses email or Keycloak username
- `"#{user_data['given_name']}.#{user_data['family_name']}"` - Creates firstname.lastname format

---

## 4. Common Issues & Solutions

| Problem | Cause | Solution |
|---------|-------|----------|
| `bad argument (expected URI object or URI string)` | Keycloak 17+ removed `/auth` prefix | Add `base_url: ''` in `client_options` |
| `Missing parameter: code_challenge_method` | Keycloak requires PKCE | Add `pkce: true` |
| `Access token invalid` (401 from API) | API using wrong URL | Check `$REST_URL` points to correct API |
| `Missing openid scope` (403) | Token missing required scope | Add `scope: 'openid email profile'` |
