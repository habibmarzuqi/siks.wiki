`SELECT 
    ad.id AS archive_id,
    ad.definitive_number,
    ad.temporary_number,
	ad.khazanah_id,
    adi.title,
	kh.title AS khazanah,
    sla.*,
    sl.*,
    sl.uniq_id AS service_uniq_id
FROM public.archive_description ad
LEFT JOIN public.archive_description_i18n adi 
    ON adi.id = ad.id
LEFT JOIN public.service_loan_archive sla 
    ON sla.archive_id = ad.id
LEFT JOIN public.service_loan sl 
    ON sl.id = sla.service_loan_id
LEFT JOIN public.khazanah kh
	ON kh.id = ad.khazanah_id
WHERE ad.temporary_number = '664' and kh.title like 'Arsip Tekstual Sekretariat Negara Kabinet Perdana Menteri RI 1950-1959 Jilid II'
ORDER BY sla.created_at DESC;
`

ubah nomor arsip dan nama khazanah
<img width="1796" height="864" alt="image" src="https://github.com/user-attachments/assets/b78455a8-3f55-415d-b1cf-7153f46db621" />
