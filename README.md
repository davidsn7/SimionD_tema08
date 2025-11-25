I. Descrieți diferențele dintre iluminarea așa cum funcționează în lumea reală și modelul de iluminare utilizat de OpenGL.

Raspuns: 

Iluminarea reala: 
1. Lumina se propaga fizic, se reflecta si se refracta in atmosfera
2. Exista reflexii multiple intre suprafete
3. Apar penumbre, reflexii colorate si transparenta
4. Intensitatea luminii depinde de proprietatile fizice ale mediului

Iluminarea in OpenGL:
1. Nu stimuleaza fizica reala, ci este o aproximare matematica
2. Fiecare vertex este calculat local
3. Nu exista reflexii, umbre reale
4. Lumina ambientala este doar o constanta, nu rezultatul reflexiilor multiple.

II. Câte surse de lumină sunt suportate în implementarea curentă a OpenGL cu ajutorul framework-ului OpenTK?

Raspuns:

OpenGL suporta 8 surse de lumina: GL_LIGHT0-GL_LIGHT7

III. Definiți iluminarea de material și specificați unde și când este utilizată aceasta.

Raspuns:

Iluminarea de material reprezinta lumina pe care un obiect o emite singur, ca si cum ar fi o sursa de lumina

Ca principale caracteristici:
1. Nu proiecteaza umbe
2. Nu depinde de nicio sursa externa

Este folosita pentru: ecrane(monitoare, telefoane), LED-uri, panouri luminoase etc.

IV. Care este efectul asupra diverselor obiecte la activarea unei surse de lumină secundare (per pct. 3), comparativ cu utilizarea unei singure surse de lumină?

Raspuns:

Principalele efecte la adaugarea unei a doua surse de lumina sunt:
1. Primirea iluminarii din mai multe directii
2. Suprafetele luicioase par mai realiste
3. Evidentierea mai puternica a detaliilor
