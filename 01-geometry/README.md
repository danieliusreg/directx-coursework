# 01 — Indexed geometry

Selected additions from the submitted geometry assignment. The cuboid uses eight vertices and 36 indices; the cylinder uses 24 segments, with two rings and cap centres. Buffer allocation and the instructor framework are omitted. The surrounding code sets the vertex and index counts and allocates arrays; the snippets are not standalone.

## Cuboid and cylinder mesh

```cpp
// Stačiakampio viršūnės
    vertices[0].position = D3DXVECTOR3(-2.0f, -1.0f, -1.0f);
    vertices[1].position = D3DXVECTOR3(2.0f, -1.0f, -1.0f);
    vertices[2].position = D3DXVECTOR3(2.0f, 2.0f, -1.0f);
    vertices[3].position = D3DXVECTOR3(-2.0f, 2.0f, -1.0f);
    vertices[4].position = D3DXVECTOR3(-2.0f, -1.0f, 1.0f);
    vertices[5].position = D3DXVECTOR3(2.0f, -1.0f, 1.0f);
    vertices[6].position = D3DXVECTOR3(2.0f, 2.0f, 1.0f);
    vertices[7].position = D3DXVECTOR3(-2.0f, 2.0f, 1.0f);

    D3DXVECTOR4 cubeColors[] = {
        {1,0,0,1}, {0,1,0,1}, {0,0,1,1}, {1,1,0,1},
        {1,0,1,1}, {0,1,1,1}, {1,1,1,1}, {0,0,0,1}
    };
    for (int i = 0; i < cubeVertexCount; i++) {
        vertices[i].color = cubeColors[i];
    }

    unsigned long cubeIndices[] = {
        0,1,2, 0,2,3, 4,5,6, 4,6,7, 0,4,7, 0,7,3,
        1,5,6, 1,6,2, 3,2,6, 3,6,7, 0,1,5, 0,5,4
    };
    memcpy(indices, cubeIndices, sizeof(cubeIndices));

    // Cilindras
    float angleStep = (2.0f * 3.14159265f) / CYLINDER_SEGMENTS;
    int vIndex = cubeVertexCount;
    int iIndex = cubeIndexCount;

    float cylinderZOffset = -1.0f;

    int frontCenter = vIndex++;
    vertices[frontCenter].position = D3DXVECTOR3(0, 0, cylinderZOffset + length / 2);
    vertices[frontCenter].color = D3DXVECTOR4(1, 1, 1, 1);

    int backCenter = vIndex++;
    vertices[backCenter].position = D3DXVECTOR3(0, 0, cylinderZOffset - length / 2);
    vertices[backCenter].color = D3DXVECTOR4(1, 1, 1, 1);

    for (int i = 0; i <= CYLINDER_SEGMENTS; i++) {
        float angle = i * angleStep;
        float x = cos(angle) * radius;
        float y = sin(angle) * radius;

        vertices[vIndex].position = D3DXVECTOR3(x, y, cylinderZOffset + length / 2);
        vertices[vIndex++].color = D3DXVECTOR4(0, 0, 0, 1);

        vertices[vIndex].position = D3DXVECTOR3(x, y, cylinderZOffset - length / 2);
        vertices[vIndex++].color = D3DXVECTOR4(0, 0, 0, 1);

        if (i > 0) {
            int base = cubeVertexCount + 2 + (i - 1) * 2;
            indices[iIndex++] = frontCenter;
            indices[iIndex++] = base;
            indices[iIndex++] = base + 2;

            indices[iIndex++] = backCenter;
            indices[iIndex++] = base + 3;
            indices[iIndex++] = base + 1;
        }
    }

    for (int i = 0; i < CYLINDER_SEGMENTS; i++) {
        int base = cubeVertexCount + 2 + i * 2;
        indices[iIndex++] = base;
        indices[iIndex++] = base + 1;
        indices[iIndex++] = base + 2;

        indices[iIndex++] = base + 1;
        indices[iIndex++] = base + 3;
        indices[iIndex++] = base + 2;
    }
```

## Time-based rotation (selected method)

```cpp
void TriangleModelClass::UpdateRotation(float deltaTime)
{
    float rotationSpeed = 1.0f; // radianai per sekundę
    m_rotationAngle += rotationSpeed * deltaTime;
    if (m_rotationAngle > D3DX_PI * 2.0f) {
        m_rotationAngle -= D3DX_PI * 2.0f;
    }
}
```
