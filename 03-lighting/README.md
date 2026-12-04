# 03 — Two-light shading

Selected calculations from the submitted LightingPhongSpecular.fx variation. Green and blue light colours contribute separately to diffuse and specular terms using the surface normal, light vectors and half vectors. The original shader interface and framework are omitted. This illustrates the per-pixel variant, not necessarily the shader selected at runtime.

## Diffuse and specular contributions

```hlsl
// --- ŠVIESOS SPALVOS --- //

    // Pirma šviesa: žalia
    float3 lightColor1 = float3(0.0f, 1.0f, 0.0f);

    // Antra šviesa: mėlyna
    float3 lightColor2 = float3(0.0f, 0.0f, 1.0f);

    // --- DIFFUSE KOMPONENTAS --- //

    // Apskaičiuojame šviesos kampą su normalė (kuo tiesiau, tuo stipriau)
    float diff1 = max(dot(normal, lightVec1), 0.0f); // taškinė šviesa
    float diff2 = max(dot(normal, lightVec2), 0.0f); // kryptinė šviesa

    // --- SPECULAR KOMPONENTAS --- //

    // Half vektoriai tarp šviesos krypties ir žiūrėjimo krypties
    float3 halfVec1 = normalize(lightVec1 + viewVec);
    float3 halfVec2 = normalize(lightVec2 + viewVec);

    // Apskaičiuojame specular blizgesį (dot tarp normalės ir half vektoriaus)
    float spec1 = pow(max(dot(normal, halfVec1), 0.0f), specularPower);
    float spec2 = pow(max(dot(normal, halfVec2), 0.0f), specularPower);

    // --- GALUTINĖ SPALVA --- //

    float3 finalColor =
        ambientMaterColor.rgb + // ambient – pastovi foninė šviesa
        diffuseMaterColor.rgb * (lightColor1 * diff1 + lightColor2 * diff2) + // diffuse
        specularMaterColor.rgb * (lightColor1 * spec1 + lightColor2 * spec2); // specular
```
