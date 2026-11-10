**Access token (curto, 15 min):** vai em toda requisição, então tem mais chance de vazar. <br>
**Refresh token (longo, 7 dias):** só é enviado a um único endpoint (/auth/refresh), então tem muito menos exposição. Fica registrado no banco, então você pode revogá-lo.

## Estrutura da tabela
```
model RefreshToken {
  id           String    @id @default(uuid())
  tokenHash    String    @unique
  familyId     String    // agrupa a cadeia de tokens de uma mesma sessão/login
  userId       String
  user         User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  expiresAt    DateTime
  revokedAt    DateTime?
  createdAt    DateTime  @default(now())

  @@index([userId])
  @@index([familyId])
}
```
revokedAt: mantém o histórico e permite detectar reuso
familyId: serve para a detecção de reuso

## Login com refresh token
