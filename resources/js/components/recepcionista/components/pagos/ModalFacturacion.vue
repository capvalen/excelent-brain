<template>
	<div>
	<div class="modal fade" id="modalFacturacion" tabindex="-1" role="dialog" aria-hidden="true">
		<div class="modal-dialog modal-dialog-centered " :class="{'modal-lg': pago?.voucher}" >
			<div class="modal-content position-relative">
				<div v-if="enviando" class="overlay-enviando">
					<div class="text-center text-white">
						<div class="spinner-border mb-2" role="status"></div>
						<p class="mb-0">Enviando comprobante electrónico...</p>
					</div>
				</div>
				<div class="modal-header">
					<h5 class="modal-title" id="exampleModalLabel">Facturación Electrónica</h5>
					        <button type="button" id="cerrModalEstado" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
				</div>

				<div class="modal-body">
					<div class="row row-cols-3">
						<div class="col">
							<div class="card impresionComprobante" @click="imprimirTicket()">
								<div class="card-body">
									<div class="">
										<div class="text-center">
											<img class="mx-auto" src="https://infocatsoluciones.com/img/pdf_logo.jpg" alt="">
											<p class="mb-0">Ticket Interno</p>
											<p class="mb-0"><small>Impresión en PDF</small></p>
										</div>
									</div>
								</div>
							</div>
						</div>
						<div class="col">
							<div class="card impresionComprobante" id="imprimirSunat" v-if="pago?.voucher" @click="imprimirComprobante('fisico')">
								<div class="card-body">
									<div class="text-center">
										<img class="mx-auto" src="https://infocatsoluciones.com/img/sunat_logo.webp" alt="">
										<p class="mb-0">Impresión Física</p>
										<p class="mb-0"><small>Comprobante SUNAT</small></p>
									</div>
								</div>
							</div>
						</div>
						<div class="col">
							<div class="card impresionComprobante" id="imprimirSunat" v-if="pago?.voucher" @click="imprimirComprobante('pdf')">
								<div class="card-body">
									<div class="text-center">
										<img class="mx-auto" src="https://infocatsoluciones.com/img/sunat_pdf.webp" alt="">
										<p class="mb-0">Documento PDF</p>
										<p class="mb-0"><small>Comprobante SUNAT</small></p>
									</div>
								</div>
							</div>
						</div>
					</div>

					<div class="mt-3" v-if="!pago?.voucher">
						<p >Datos principales para facturación:</p>
						<div class="mb-2">
							<label class="form-label">Tipo de Comprobante</label>
							<select class="form-select" id="sltTipo" v-model="facturacion.tipoEmision" @change="cambiarEmision()">
								<option value="01">Factura electrónica</option>
								<option value="03">Boleta electrónica</option>
							</select>
						</div>
						<div class="mb-2 d-none">
							<label class="form-label">Fecha del documento</label>
							<input type="date" class="form-control" disabled :value="hoy" >
						</div>

						<div class="row g-2 mb-2">
							<div class="col-8">
								<label class="form-label">Tipo de documento</label>
								<select class="form-select" v-model="facturacion.tipoDocumento" @change="cambioCliente()">
									<option value="1">DNI</option>
									<option value="6">RUC</option>
									<option value="0">Cliente Simple</option>
									<option value="4">Carnet de extranjería</option>
								</select>
							</div>
							<div class="col-4 d-flex align-items-end justify-content-center">
								<button v-if="facturacion.tipoDocumento === '1' || facturacion.tipoDocumento === '4'" class="btn btn-outline-primary" @click="buscarReniec()"><span><img src="https://infocatsoluciones.com/img/reniec_logo.webp" style="width: 15px" alt=""></span> RENIEC</button>
								<button v-if="facturacion.tipoDocumento === '6' " class="btn btn-outline-primary" @click="buscarSunat()"><span><img src="https://infocatsoluciones.com/img/sunat_logo.webp" style="width: 15px" alt=""></span> SUNAT</button>
							</div>
						</div>

						<div class="mb-2" v-if="facturacion.tipoDocumento !== '0'">
							<label class="form-label"># de Documento</label>
							<input type="text" class="form-control" placeholder="" v-model="facturacion.ruc" @keypress="preventSpace" maxlength="11">
						</div>
						<div class="mb-2" v-if="facturacion.tipoDocumento !== '0'">
							<label class="form-label">Razón social</label>
							<input type="text" class="form-control" placeholder="" v-model="facturacion.razonSocial">
						</div>
						<div class="mb-2" v-if="facturacion.tipoDocumento !== '0'">
							<label class="form-label">Dirección</label>
							<input type="text" class="form-control" placeholder="" v-model="facturacion.direccion">
						</div>
						<div class="mb-2">
							<label class="form-label">Apoderado</label>
							<input type="text" class="form-control" placeholder="" v-model="facturacion.apoderado">
						</div>
						<div class="mb-2 text-end">
							<button class="btn btn-sm btn-outline-primary" @click="addItem()"><i class="fa-solid fa-plus"></i> Nuevo item</button>
						</div>
						<div class="mb-2" >
							<div class="row">
								<div class="col-2 fw-bold">Cant.</div>
								<div class="col-7 fw-bold">Concepto</div>
								<div class="col-3 fw-bold">SubTotal</div>
							</div>
							<div class="row mb-2" v-for="(item, index) in facturacion.conceptos">
								<div class="col-2"><input class="form-control" type="number" step="1" min="1" v-model="item.cantidad"></div>
								<div class="col-7 d-flex">
									<button v-if="index>0" class="btn-sm btn-outline-danger border-0" @click="facturacion.conceptos.splice(index,1)">
									<i class="fa-solid fa-xmark"></i></button>
									<input class="form-control" type="text" v-model="item.nombre">
								</div>
								<div class="col-3"><input class="form-control" type="number" step="0.1" min="0" v-model="item.precio"></div>
							</div>
							<div class="row mb-2 fw-bold" v-if="facturacion.conceptos.length > 1">
								<div class="col-9 text-end">Total</div>
								<div class="col-3">{{ totalConceptos }}</div>
							</div>
						</div>

						<div class="mb-2" v-show="facturacion.tipoEmision=='01'">
							<label class="form-label">Tipo de pago</label>
							<select class="form-select" v-model="facturacion.tipoPago" @change="cambiarContado()">
								<option>Contado</option>
								<option>Crédito</option>
							</select>
						</div>

						<div v-if="facturacion.tipoPago === 'Crédito' && facturacion.tipoEmision=='01'"> <!-- solo facturas pueden programar fechas -->
							<div class="d-flex justify-content-between mt-3">
								<p class="mb-1 ">Cronograma de fechas y montos</p>
								<button class="btn btn-outline-secondary btn-sm" @click="agregarMontoFecha()"><i class="fa-solid fa-plus"></i></button>
							</div>
							<template v-if="facturacion.montosFechas.length > 0">
								<div class="card" >
									<div class="card-body">
										<div class="row g-2 align-items-end mb-2" v-for="(item, index) in facturacion.montosFechas" :key="index">
											<div class="col-6">
												<label class="form-label"><i class="fa-regular fa-calendar"></i> Fecha (cuota {{index+1}})</label>
												<input type="date" class="form-control" v-model="item.fecha" :min="hoy">
											</div>
											<div class="col-6">
												<label class="form-label">Monto</label>
												<input type="number" class="form-control" step="1.0" placeholder="0.00" v-model.number="item.monto">
											</div>
										</div>
									</div>
								</div>
							</template>
							
						</div>

						<div class="d-flex mt-3">
							<button class="btn btn-block btn-primary" :disabled="enviando" @click="generarComprobante()">
								<span v-if="enviando" class="spinner-border spinner-border-sm me-1" role="status" aria-hidden="true"></span>
								<img v-else src="https://infocatsoluciones.com/img/sunat_logo.webp" style="width: 15px" alt="">
								{{ enviando ? 'Enviando...' : 'Generar comprobante' }}
							</button>
						</div>
					
					</div>
					<div class="mt-3 d-none justify-content-center " v-if="pago?.voucher" @click="irPanelBaja()">
						<button class="btn btn-outline-danger"><i class="fa-solid fa-download"></i> ¿Dar de baja al comprobante?</button>
					</div>
				</div>

			
			</div>
		</div>
	</div>
	<transition name="toast-dni">
		<div v-if="notificacion.visible" class="toast-dni" :class="notificacion.tipo">
			<i :class="notificacion.tipo === 'exito' ? 'fa-solid fa-circle-check' : 'fa-solid fa-circle-exclamation'"></i>
			<span>{{ notificacion.mensaje }}</span>
		</div>
	</transition>
	</div>
</template>
<script>
import moment from 'moment'
import alertify from 'alertifyjs'

export default{
	name: 'ModalFacturacion',
	data(){ return{
		hoy: moment().format('YYYY-MM-DD'),
		enviando: false,
		notificacion:{ visible: false, tipo: 'exito', mensaje: '' },
		notificacionTimer: null,
		facturacion:{
			tipoEmision:'03',
			fecha: '',
			tipoDocumento: '1',
			ruc: '',
			razonSocial: '',
			direccion: '',
			conceptos:[],
			conceptoPago: '',
			monto:0,
			tipoPago: 'Contado',
			apoderado: '',
			montosFechas: [
			]
		}
	}},
	props:{
		idSede:null, pago:null
	},
	computed:{
		sede(){
			const sedes = {
				1: { nombre: 'eltambo', idSede: 1, ruc: '20601862329', idLocal: 1 },
				2: { nombre: 'sancarlos', idSede: 2, ruc: '20614202476', idLocal: 1 },
				4: { nombre: 'sancarlos', idSede: 4, ruc: '20614202476', idLocal: 2 } //idLocal: juego de sedes en el facturador final (Huáscar)
			}
			return sedes[this.idSede] || sedes[1]
		},
		totalConceptos(){
			return this.facturacion.conceptos.reduce((acc, item) => acc + (Number(item.cantidad) || 0) * (Number(item.precio) || 0), 0).toFixed(2)
		}
	},
	methods:{
		agregarMontoFecha(){
			event.preventDefault()
			let ultimo = this.facturacion.montosFechas[this.facturacion.montosFechas.length - 1]
			console.log(ultimo)
			//validar que el ultimo dato tenga fecha y valor mayor a 0, si fuera undefined se omite la validación
			if(ultimo && (ultimo.fecha === '' || ultimo.monto <= 0)) return
			
			
			this.facturacion.montosFechas.push({
				fecha: '',
				monto: 0
			})
		},
		cambioCliente(){
			if(this.facturacion.tipoDocumento === '0'){
				this.facturacion.ruc = '00000000'
				this.facturacion.razonSocial = 'Cliente Simple'
				this.facturacion.direccion = '-'
			}else{
				this.facturacion.ruc = ''
				this.facturacion.razonSocial = ''
				this.facturacion.direccion = ''
			}
		},
		preventSpace(event) {
      // Si la tecla presionada es espacio (código 32)
      if (event.keyCode === 32 || event.key === ' ') {
        event.preventDefault(); // Evita que se ingrese el espacio
      }
    },
		mostrarNotificacion(mensaje, tipo){
			if(this.notificacionTimer) clearTimeout(this.notificacionTimer)
			this.notificacion = { visible: true, tipo, mensaje }
			this.notificacionTimer = setTimeout(() => {
				this.notificacion.visible = false
			}, 5000)
		},
		async buscarReniec(){
			if(this.facturacion.ruc == ''){
				alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'Campo DNI/RUC está vacío', 'danger', 10);
				return
			}
			this.$swal.fire({
				title: 'Buscando paciente',
				timer: 1000, //1 seg
				timerProgressBar: true,
				didOpen: () => {
					timerProgressBar: true,
					this.$swal.showLoading()
				},
			})
			
			if(this.facturacion.ruc>0){ //Busca en la BD externa (RENIEC) - worker Infocat
				try{
					let respReniec = await this.axios.get('https://dnis.infocat.workers.dev/api/dni/'+this.facturacion.ruc+'/demo-fb2a1f6e5d4c3b2a1f6')
					let datos = respReniec.data && respReniec.data.data ? respReniec.data.data : respReniec.data
					// formato del worker: {dni, apellido: "PATERNO MATERNO", nombre: "NOMBRES", completo}
					let nombres = datos.nombres || datos.nombre || ''
					let apellidos = datos.apellido || datos.apellido_paterno || datos.apellidoPaterno || ''
					let razon = (apellidos + ' ' + nombres).trim()
					if(respReniec.status === 200 && razon !== ''){
						this.facturacion.razonSocial = razon.replace(/\s+/g, ' ')
						this.facturacion.direccion = '-'
						this.mostrarNotificacion('DNI encontrado: ' + this.facturacion.razonSocial, 'exito')
						return
					}else{
						this.facturacion.ruc = ''
						this.facturacion.razonSocial = ''
						this.facturacion.direccion = ''
						this.mostrarNotificacion('DNI no ubicado', 'error')
					}
				}catch(error){
					this.mostrarNotificacion('No se pudo consultar RENIEC', 'error')
				}
			}
			this.facturacion.razonSocial = this.facturacion.razonSocial.replace(/\s+/g, ' ')
		},
		async buscarSunat(){
			if(this.facturacion.ruc.length < 11) {
				this.$swal.fire({
					icon: "error",
					title: 'RUC Inválido',
					timer: 1500, //1 seg
				})
				return false
			}
			this.$swal.fire({
				title: 'Buscando RUC en Sunat...',
				timer: 1000, //1 seg
				timerProgressBar: true,
				didOpen: () => {
					timerProgressBar: true,
					this.$swal.showLoading()
				},
			})
			
			let resp = await this.axios.get("/api/buscarRUC/"+this.facturacion.ruc )
			if(resp.status === 200 ){ //esta en la BD local
				let datos = resp.data
				this.facturacion.ruc = datos.ruc.trim()
				this.facturacion.razonSocial = datos.razonSocial.trim()
				this.facturacion.direccion = datos.direccion.trim()
				this.facturacion.razonSocial = this.facturacion.razonSocial.replace(/\s+/g, ' ')
				return

			}
			this.$swal.fire({
				title: 'RUC no ubicado',
				timer: 1000, //1 seg
			})
		},
		cambiarContado(){
			if(this.facturacion.tipoPago === 'Contado'){
				this.facturacion.montosFechas = []
				return
			}
			this.agregarMontoFecha()
		},
		imprimirTicket(){
			const url = `/api/pdfExtraCupon/${this.pago.id}?token=${localStorage.getItem('token')}`;
			window.open(url, '_blank');
		},
		generarComprobante(){
			if( this.enviando ) return
			if( !this.validaciones() ) return
			this.enviando = true
			let url = null
			let empresa = null
			let cliente = null
			let jsonProductos = []
			
			if( process.env.NODE_ENV === 'production' ) url = 'https://apps.infocatsoluciones.com/excelentemente/'+this.sede.nombre+'/php/insertarBoleta_v4.php'
			else url = 'http://localhost/pluginSunat/php/insertarBoleta_v4.php'


			let comprobantes = { '01': 'FE01', '03': 'BE01', '0': '', '-1': '' }
			let comprobantes_huascar = { '01': 'FE02', '03': 'BE02', '0': '', '-1': '' }
			

			if(this.idSede == 1) {//El Tambo
				empresa = {
					ruc: '20601862329',
					crearArchivo: 0,
					facturador: "",
					sucursal: "001",
					idLocal: this.sede.idLocal
				}
				
			}
			if(this.idSede == 2 || this.idSede == 4) {//San carlos (2) y Huascar (4)
				empresa = {
					ruc: '20614202476',
					crearArchivo: 0,
					facturador: "",
					sucursal: "001",
					idLocal: this.sede.idLocal //juego de sedes en el facturador final
				}
			}

			cliente = {dni: this.facturacion.ruc, razon: this.facturacion.razonSocial, direccion:this.facturacion.direccion,
				contado: this.facturacion.tipoPago == 'Contado' ? 1 : 2,
				fechaCredito : this.facturacion.montosFechas,
				adelanto: 0,
				montoCredito: this.facturacion.montosFechas.reduce((acc, item) => acc+item.monto, 0 ),
				descuentos: 0,
				observaciones: this.facturacion.apoderado
			}

			jsonProductos = this.facturacion.conceptos
			
			let nuevaSerie = this.idSede == 4 ? comprobantes_huascar : comprobantes
			let cabecera = { tipo: this.facturacion.tipoEmision, serie: nuevaSerie[this.facturacion.tipoEmision], fecha: this.hoy }

			console.log('psod',jsonProductos)
			this.axios.post(url, { empresa, cliente, cabecera, jsonProductos })
			.then(resp => {
				console.log(resp.data)
				this.registrarSerie(resp.data.cliente.serie+'-'+resp.data.cliente.correlativo)
			})
			.catch(error=>{
				this.$swal.fire({
					icon: "error",
					title: 'Hubo un error al enviar el comprobante',
					timer: 1500, //1 seg
				})
			})
			.finally(() => {
				this.enviando = false
			})

		},
		validaciones(){
			let valor = true

			//validaciones generales:
			if( this.facturacion.ruc == '' || this.facturacion.razonSocial == '' ){
				alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'Falta rellenar datos: DNI, Razón Social', 'danger', 10);
				valor = false
				return false
			}
			/* if( this.facturacion.monto <= 0 ){
				alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'Monto incorrecto', 'danger', 10);
				valor = false
			}
			if( this.facturacion.conceptoPago == '' ){
				alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'Se debe rellenar un concepto', 'danger', 10);
				valor = false
			} */
			this.facturacion.conceptos.forEach(item=>{
				if(item.nombre == ''){
					alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'Se debe rellenar todos los conceptos', 'danger', 10);
					valor = false
					return false;
				}
				if(item.precio <= 0){
					alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'No pueden haber precios con 0', 'danger', 10);
					valor = false
					return false;
				}
				if(item.cantidad <= 0){
					alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'No pueden haber cantidad con 0', 'danger', 10);
					valor = false
					return false;
				}
				item.subTotal = item.cantidad * item.precio
			})

			/* if( this.facturacion.tipoEmision == '01' ){ //facturas

			}
			if( this.facturacion.tipoEmision == '03' ){ //boletas
			} */
			return valor
		},
		registrarSerie(serie){
			//registrar en pagos de BD consultorio
			this.pago.voucher = serie
			this.axios.patch('/api/paymentExtra/'+this.pago.id, {voucher: this.pago.voucher})
			alertify.notify('<i class="fa-solid fa-circle-check"></i> ' + 'Comprobante registrado exitosamente', 'success', 10);
		},
		async imprimirComprobante(tipo){
			let url = null
			if( process.env.NODE_ENV === 'production' ){
				url = 'https://apps.infocatsoluciones.com/excelentemente/'+this.sede.nombre+'/php/apiComprobantePorCorrelativo.php'}
			else url = 'http://127.0.0.1/pluginSunat/php/apiComprobantePorCorrelativo.php'

			
			let resp = await this.axios.post( url , {correlativo:this.pago.voucher })
			let datos = await resp.data
			console.log(datos)

			let cuerpo = {
				// Datos del comprobante
				rucEmisor: datos.empresa.ruc,
				tipoComprobante: `0${datos.cabecera.factTipoDocumento}`,           // 01=Factura, 03=Boleta, etc.
				serie: datos.cabecera.factSerie,
				correlativo: datos.cabecera.factCorrelativo,
				totalFinal: datos.cabecera.totalFinal,
				fecha: datos.cabecera.fechaEmision,
				fechaLat: moment(datos.cabecera.fechaEmision).format('DD/MM/YYYY'),          // Fecha en formato latino
				tipoCliente: datos.cabecera.factTipoDocumento,                // 6=RUC, 1=DNI, etc.
				docClient: datos.cabecera.dniRUC,
				cliente: datos.cabecera.razonSocial,
				direccion: '-',
				observaciones: datos.cabecera.observaciones,
				esServicio: 1,                   // 1=Servicio, 0=Producto (cambia el header)
				
				// Tipo de documento
				queEs: datos.cabecera.queDoc,
				ticketera: 'CAJA',
				
				// Como es 1 solo servicio, solo abregamos 1 opción
				productos: [
					{
						descripcion: datos.detalles[0].descripcionItem.replace(/\|/g, ' '),
						cantidad: 1, //porque es servicio
						undCorto: datos.detalles[0].codUnidadMedida,
						preProducto: datos.detalles[0].mtoPrecioVenta, // Precio unitario
						precio: datos.detalles[0].mtoPrecioVenta, // Subtotal (cantidad * precio unitario)
					},
					/* {
						descipcion: 'Producto B',
						cantidad: 1,
						undCorto: 'UND',
						preProducto: 18.00,
						precio: 18.00
					} */
				],
				
				exonerado: '0.00',
				igvFinal: datos.cabecera.IGVFinal,
				costoFinal: datos.cabecera.costoFinal,            // Subtotal sin IGV
				descuento: 0,                    // Descuento global (opcional)
				monedas: datos.cabecera.desLeyenda
			}

			if(tipo == 'fisico'){
				fetch('http://127.0.0.1/pluginSunat/printComprobante.php',{
					method:'POST', headers: { 'Content-Type': 'application/json'},
					body: JSON.stringify(cuerpo)
				})
				.then(response =>{
					console.log('Impresión exitosa:', response.text());
				})
				.catch(error => {
					console.error('Error en impresión:', error);
				});
			}
			if(tipo=='pdf'){
				let token = btoa( cuerpo.serie+'-'+cuerpo.correlativo )
				window.open('https://apps.infocatsoluciones.com/excelentemente/' + this.sede.nombre + `/ticket.php?serie=${cuerpo.serie}&correlativo=${cuerpo.correlativo}&token=${token}`, '_blank');
			}
		},
		irPanelBaja(){
			window.open('https://apps.infocatsoluciones.com/excelentemente/'+this.sede.nombre+'/php/accesoFast.php?token='+process.env.FACTURACION_TOKEN+'&idSede='+this.sede.idSede, '_blank');
		},
		cambiarEmision(){
			if( this.facturacion.tipoEmision == '03'){ //boletas, seteamos al contado
				this.facturacion.tipoPago = 'Contado'
			}
		},
		addItem(){
			this.facturacion.conceptos.push({
				id: 1, //libre
				nombre: '',
				cantidad: 1, //es servicios
				unidad: 'Und.',
				unidadSunat: 'NIU', //servicios
				precio: 0,
				descuento: 0,
				afecto: '1', //gravado
				subTotal: 0 //sub
			})
		}
	},
	watch:{
		'pago': {
			immediate: true, // DEBUG: permite que el watcher se ejecute con pagoDebug, que nunca cambia
			handler: function(newVal){
			if(this.pago.dniCliente){
				if(newVal.voucher) return;
				this.facturacion.ruc = newVal.dniCliente				
				this.buscarReniec()
				let conceptoPago = '';
				if( parseInt(newVal.idMembresia) >0 )
					conceptoPago = 'Pago de membresía'
				else{
					const servicio = {"0":"Certificado","1":"Paquete Membresía","2":"Paquete Kurame","3":"Informe","4":"Otros","5":"Pago de cita","7":"Pago de membresía","8":"Adelanto de cita","15":"Pago de membresía","16":"Revaluación gratuita"}
					conceptoPago = servicio[newVal.type]+' '+ newVal.detalle.replace(/\//g, '-');
				}
				this.facturacion.conceptos = []
				this.facturacion.conceptos.push({
					id: 1, //libre
					nombre: conceptoPago,
					cantidad: 1, //es servicios
					unidad: 'Und.',
					unidadSunat: 'ZZ', //servicios
					precio: newVal.price,
					descuento: 0,
					afecto: '1', //gravado
					subTotal: newVal.price
				});
				//this.facturacion.monto = newVal.price
			}
			}
		}
	}
}
</script>
<style>
.overlay-enviando{
	position: absolute;
	top: 0;
	left: 0;
	right: 0;
	bottom: 0;
	z-index: 1060;
	display: flex;
	align-items: center;
	justify-content: center;
	background-color: rgba(0, 0, 0, 0.55);
	border-radius: inherit;
}
.impresionComprobante{
	cursor:pointer;
	transition: box-shadow 0.2s ease;
}
.impresionComprobante:hover{
	box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}
.impresionComprobante img{
	width: 55px;
}
.impresionComprobante img + p{
	font-weight: 600;
}
.impresionComprobante img + p + p small{
	color: #6c757d;
}
.form-select{
	color: #6e707e;
}
.toast-dni{
	position: fixed;
	bottom: 24px;
	right: 24px;
	z-index: 2000;
	display: flex;
	align-items: center;
	gap: 8px;
	padding: 10px 16px;
	border-radius: 8px;
	background-color: #ffffff;
	font-size: 0.9rem;
	box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
	border: 1px solid transparent;
}
.toast-dni.exito{
	border-color: #198754;
	color: #198754;
}
.toast-dni.error{
	border-color: #dc3545;
	color: #dc3545;
}
.toast-dni-enter-active, .toast-dni-leave-active{
	transition: opacity 0.3s, transform 0.3s;
}
.toast-dni-enter, .toast-dni-leave-to{
	opacity: 0;
	transform: translateY(10px);
}
</style>