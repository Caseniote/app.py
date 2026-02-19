import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt
import io

# Configuration de la page
st.set_page_config(page_title="Générateur d'Infographie ETP", layout="wide")

st.title("📊 Générateur d'Infographie de Personnel (ETP)")
st.write("Modifiez les données dans le tableau ci-dessous pour mettre à jour l'infographie.")

# Données par défaut (basées sur votre message)
data = {
    "Service / Métier": ["Soins Support (Med)", "UMASP (Médecin)", "UMASP (IDE)", "UMASP (Psycho)", "Diététique", "Douleur PM", "Douleur PNM"],
    "2016": [3.0, 2.0, 2.0, 0.4, 6.0, 3.2, 2.7],
    "2017": [3.0, 2.0, 2.0, 0.4, 6.0, 3.2, 2.7],
    "2018": [0.0, 2.0, 2.0, 0.4, 6.0, 0.0, 0.0],
    "2019": [0.0, 2.0, 2.0, 0.4, 6.0, 0.0, 0.0],
    "2020": [0.0, 2.0, 2.0, 0.4, 6.0, 0.0, 0.0],
    "2021": [0.0, 1.5, 2.0, 0.4, 6.0, 0.0, 0.0],
    "2022": [0.0, 1.5, 2.0, 0.4, 6.0, 0.0, 0.0],
    "2023": [0.0, 1.5, 2.0, 0.4, 6.0, 0.0, 0.0],
    "2024": [0.0, 1.5, 2.0, 0.4, 6.0, 0.0, 0.0],
    "2025": [0.0, 1.5, 2.0, 0.4, 6.0, 0.0, 0.0],
}

df_default = pd.DataFrame(data)

# Éditeur de données interactif
df = st.data_editor(df_default, num_rows="dynamic", use_container_width=True)

def generate_chart(df):
    years = [col for col in df.columns if col.isdigit()]
    services = df["Service / Métier"].tolist()
    
    fig, ax = plt.subplots(figsize=(12, len(services) * 1.2))
    
    # Paramètres de design
    colors = ["#348abd", "#7aad71", "#e24a33", "#988ed5", "#fbc02d", "#ff8a65", "#7e57c2"]
    
    for i, service in enumerate(services[::-1]): # Inverser pour l'affichage haut-bas
        row = df[df["Service / Métier"] == service].iloc[0]
        color = colors[i % len(colors)]
        
        for j, year in enumerate(years):
            etp = float(str(row[year]).replace(',', '.'))
            if etp > 0:
                # Dessiner le ruban (l'épaisseur est proportionnelle à l'ETP)
                thickness = etp / 5  # Ajuster le diviseur pour l'échelle visuelle
                ax.add_patch(plt.Rectangle((j, i - thickness/2), 1, thickness, 
                                           color=color, alpha=0.8, edgecolor='white', linewidth=0.5))
    
    # Configuration des axes
    ax.set_yticks(range(len(services)))
    ax.set_yticklabels(services[::-1], fontsize=11, fontweight='bold')
    ax.set_xticks(np.arange(len(years)) + 0.5)
    ax.set_xticklabels(years)
    
    ax.spines['top'].set_visible(False)
    ax.spines['right'].set_visible(False)
    ax.spines['left'].set_visible(False)
    ax.grid(axis='x', linestyle='--', alpha=0.3)
    
    plt.title("ÉVOLUTION DU PERSONNEL HOSPITALIER (ETP)", fontsize=16, pad=30, fontweight='bold')
    return fig

import numpy as np
if st.button("Générer l'image"):
    fig = generate_chart(df)
    st.pyplot(fig)
    
    # Bouton de téléchargement
    buf = io.BytesIO()
    fig.savefig(buf, format="png", bbox_inches='tight')
    st.download_button(label="Télécharger l'infographie en PNG", data=buf.getvalue(), file_name="infographie_etp.png", mime="image/png")
