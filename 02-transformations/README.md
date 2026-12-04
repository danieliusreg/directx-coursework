# 02 — Animated transformations

Selected additions from the second assignment. A four-second animation cycle drives object rotation, scaling and translation. The camera moves along a sinusoidal path; the submitted project uses an orthographic projection. The original rendering framework is omitted.

## Animation parameters

```cpp
float time = (float)(timeGetTime() % 4000) / 4000.0f;
	float m_TriangleRotationX = -210.0f + time * 230.0f;

	float scaleY = 2.5f - time * 1.0f;
	float posX = -6.0f + time * 12.0f;
	float posY = -3.0f + time * 6.0f;
```

## Camera motion

```cpp
float camX = sinf(time * D3DX_PI * 2.0f) * 10.0f;
	float camY = cosf(time * D3DX_PI * 2.0f) * 5.0f;
	float camZ = -20.0f;

	m_Transform->SetCameraPosition(D3DXVECTOR3(camX, camY, camZ));
	m_Transform->SetCameraTarget(D3DXVECTOR3(0.0f, 0.0f, 0.0f));
	m_Transform->SetCameraUPV(D3DXVECTOR3(0.0f, 1.0f, 0.0f));
```

## World matrix composition

```cpp
D3DXMatrixScaling(&scaleMatrix, 1.0f, scaleY, 1.0f);
	D3DXMatrixRotationX(&rotationMatrix, D3DXToRadian(m_TriangleRotationX));
	D3DXMatrixTranslation(&translationMatrix, posX, posY, 0.0f);
	
	worldMatrix = scaleMatrix * rotationMatrix * translationMatrix;
```
