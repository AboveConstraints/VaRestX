---
name: varestx
description: Use when writing, reviewing or debugging Unreal Engine code or Blueprints that use the VaRestX (VaRest) plugin for HTTP/REST requests and JSON — UVaRestRequestJSON, UVaRestJsonObject, UVaRestJsonValue, UVaRestSubsystem, UVaRestLibrary, SSE streaming, multipart uploads, OAuth/JWT/PKCE helpers. Triggers on "VaRest", "VaRestX", "Construct Json Request", "UVaRest*", or HTTP/JSON work in a UE project that has VaRestX.uplugin.
---

# VaRestX

VaRestX is an Unreal Engine 5 plugin (this release targets UE 5.9; earlier engines use earlier releases) that wraps UE's `HTTP` and `Json` modules in Blueprint-friendly UObjects. Full API reference: [references/api.md](references/api.md). Read it before you use a function you're not sure exists.

> VaRestX is discontinued after UE 5.9. For newer engines, point the user to the original plugin, **VaRest2**: https://github.com/ufna/VaRest. Its API may differ, so don't assume that anything in this skill applies to it.

## Project setup

- The `.uproject` enables the plugin as `"VaRestX"`. The legacy name `"VaRest"` does not load it.
- The C++ module is still called **`VaRest`**. Add it to `PublicDependencyModuleNames` in `*.Build.cs`: `"VaRest"` (plus `"Json"`, `"HTTP"` if you touch `FJsonObject`/`IHttpRequest` directly).
- Includes: `VaRestSubsystem.h`, `VaRestRequestJSON.h`, `VaRestJsonObject.h`, `VaRestJsonValue.h`, `VaRestLibrary.h`, `VaRestTypes.h`.
- Settings: Project Settings → Plugins → VaRestX (`/Script/VaRest.VaRestSettings`). Keep **Extended Log** off in shipping builds, because it logs request bodies. Leave **Use Chunked Parser** off.

## Canonical request (C++)

```cpp
#include "VaRestSubsystem.h"
#include "VaRestRequestJSON.h"
#include "VaRestJsonObject.h"

void UMyComponent::Search(const FString& Query)
{
    UVaRestSubsystem* VaRest = GEngine->GetEngineSubsystem<UVaRestSubsystem>();
    UVaRestRequestJSON* Req = VaRest->ConstructVaRestRequestExt(EVaRestRequestVerb::POST, EVaRestRequestContentType::json);

    Req->SetBearerToken(Token);
    Req->SetTimeout(10.f);
    Req->GetRequestObject()->SetStringField(TEXT("query"), Query);

    Req->OnRequestComplete.AddDynamic(this, &UMyComponent::OnSearchComplete); // UFUNCTION(), signature (UVaRestRequestJSON*)
    Req->OnRequestFail.AddDynamic(this, &UMyComponent::OnSearchFail);
    Req->ProcessURL(TEXT("https://api.example.com/v1/search"));
}

void UMyComponent::OnSearchComplete(UVaRestRequestJSON* Req)
{
    const int32 Code = Req->GetResponseCode();
    if (Code < 200 || Code >= 300)
    {
        UE_LOG(LogTemp, Warning, TEXT("HTTP %d: %s"), Code, *Req->GetResponseContentAsString());
        return;
    }
    UVaRestJsonObject* Json = Req->GetResponseObject();
    // ...
}
```

Blueprint equivalent: **Construct Json Request** (subsystem) → Set Bearer Token / Set Timeout → Get Request Object → Set * Field → Bind Event to On Request Complete / On Request Fail → **Process URL**. For a one-node flow, use the latent **Apply URL**, or subsystem **Call URL** with a callback delegate.

## Rules that prevent real bugs

1. **HTTP errors are not failures.** `OnRequestFail` fires only on transport failure (no connection, DNS, timeout, cancelled). A 401, 404 or 500 fires **`OnRequestComplete`**. Always check `GetResponseCode()` in the complete handler.
2. **Non-JSON or non-object bodies.** If the body isn't a JSON object, `GetResponseObject()` is empty and `bIsValidJsonResponse` is false. Read `GetResponseContentAsString()` / `GetResponseContent()` instead. For a top-level JSON **array**, use `GetResponseValue()->AsArray()` (default parser only).
3. **Numbers are `float` by default.** `GetNumberField`/`SetNumberField` lose precision above ~16.7M. For IDs, timestamps and money, use `GetInt64Field`/`SetInt64Field`, `GetIntegerField`, or `SetNumberFieldDouble`.
4. **Nested reads:** use `GetFieldByPath(TEXT("a.b.c"))`. It returns a `UVaRestJsonValue*` or nullptr, so null-check it before `AsString()` etc.
5. **Reusing a request:** `ResetRequestData()` keeps headers, so an old `Authorization` survives. Use `ResetRequestData(true)` to clear them, or construct a new request.
6. **Lifetime.** A request roots itself while in flight and un-roots on completion. If you keep a request or JSON object past the handler, store it in a `UPROPERTY()`; otherwise it can be garbage-collected.
7. **Delegates are dynamic multicast.** Handlers must be `UFUNCTION()`s with matching signatures. Use `AddDynamic`, and `RemoveAll(this)` if you reuse the request.
8. **Cancellation:** `Req->Cancel()` aborts the underlying HTTP request. Tag related requests with `AddTag("auth")` and cancel them in bulk with `UVaRestRequestJSON::CancelRequestsByTag("auth")` (for example, on logout or level change).
9. **Default content type is `x_www_form_urlencoded_url`, not JSON.** A request from `ConstructVaRestRequest()` (Blueprint: *Construct Json Request (Empty)*) sends request-object fields as URL query params. Use `ConstructVaRestRequestExt(Verb, EVaRestRequestContentType::json)` or call `SetContentType(json)` to send a JSON body.
10. **`ExecuteProcessRequest()`** needs `SetURL()` first. Prefer `ProcessURL(Url)`.

## Common recipes

**Form/URL params:** `SetContentType(x_www_form_urlencoded_url)` (query string) or `x_www_form_urlencoded_body`. Fields come from the request object. Use `UVaRestLibrary::PercentEncode` for hand-built URLs.

**Multipart upload:**
```cpp
Req->SetVerb(EVaRestRequestVerb::POST);
Req->SetContentType(EVaRestRequestContentType::multipart_form_data);
Req->AddMultipartTextField(TEXT("title"), TEXT("Avatar"));
Req->AddMultipartFileField(TEXT("file"), TEXT("avatar.png"), PngBytes, TEXT("image/png"));
Req->OnRequestProgress.AddDynamic(this, &UMyComponent::OnProgress); // (Req, int64 Sent, int64 Received)
```

**Raw binary body:** `SetContentType(binary)` + `SetBinaryContentType("application/octet-stream")` + `SetBinaryRequestContent(Bytes)`.

**Download to disk:** after completion, `Req->SaveResponseToFile(Path)`.

**Server-Sent Events / LLM token streaming:**
```cpp
Req->SetStreamResponse(true);                 // adds Accept: text/event-stream
Req->GetRequestObject()->SetBoolField(TEXT("stream"), true);
Req->OnStreamChunk.AddDynamic(this, &UChat::OnChunk);   // (Req, FString Data), on the game thread
Req->OnRequestComplete.AddDynamic(this, &UChat::OnEnd); // stream closed
```
`Data` is raw text. Parse it with `VaRest->DecodeJsonValue(Data)` and skip sentinels such as `[DONE]`. Use `OnStreamEvent(Req, EventType, Data, Id)` when the event type matters. There's no auto-reconnect. When streaming, there's no response JSON object at completion.

**OAuth 2.0 PKCE:**
```cpp
const FString Verifier  = UVaRestLibrary::GeneratePkceVerifier();
const FString Challenge = UVaRestLibrary::PkceChallengeS256(Verifier);
const FString AuthUrl   = UVaRestLibrary::BuildAuthorizationUrl(Endpoint, {
    {TEXT("response_type"), TEXT("code")}, {TEXT("client_id"), ClientId},
    {TEXT("redirect_uri"), Redirect}, {TEXT("code_challenge"), Challenge},
    {TEXT("code_challenge_method"), TEXT("S256")} });
// token response: UVaRestLibrary::ParseFormUrlEncoded(Body) or GetResponseObject()
```

**JWT:** `DecodeJwtPayload(Token)` → `UVaRestJsonObject*`; `IsJwtExpired(Token, 30)`. These **do not verify signatures**, so never base authorization decisions on decoded claims from an untrusted source.

**Local JSON:** `VaRest->LoadJsonFromFile(Path)`, `JsonObj->WriteToFilePath(Path)`, `VaRest->DecodeJsonObject(String)`, `JsonObj->EncodeJsonToSingleString()`.

## Security defaults

- Never hard-code API keys or secrets in Blueprints or shipped C++. Anything in a packaged build can be extracted. Route secret-bearing calls through your own backend.
- MD5/SHA-1 helpers are for cache keys only. Use `StringToSha256` / `BytesToSha256` when a hash matters.
- Keep Extended Log off outside development.
