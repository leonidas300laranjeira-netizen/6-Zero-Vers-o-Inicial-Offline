import asyncio
from bleak import BleakScanner, BleakBeacon

# IDENTIDADES DO MANIFESTO
MEU_ID = "LOBO-1"
CONTATOS = ["RAIO-V"]

async def motor_mesh_60():
    print(f"--- MESH 60 ATIVO: {MEU_ID} ---")
    
    # FUNÇÃO DE ESCUTA (PESCAR MENSAGENS NO AR)
    def detectar(device, data):
        nome = data.local_name
        if nome and nome.startswith("M60:"):
            p = nome.split(":") # M60:DE:PARA:MSG
            if p[2] == MEU_ID and p[1] in CONTATOS:
                print(f"\n✅ MENSAGEM DE {p[1]}: {p[3]}")
            else:
                print(f"🔘 MULA: Repassando pacote de {p[1]}...")

    # FUNÇÃO DE GRITAR (INJETAR NO RÁDIO)
    # Aqui o app 'troca o nome' do rádio para a mensagem
    scanner = BleakScanner(detectar)
    await scanner.start()
    
    while True:
        # Simula o envio contínuo para as mulas captarem
        print("📡 Pulsando sinal na metrópole...")
        await asyncio.sleep(5)

asyncio.run(motor_mesh_60())
